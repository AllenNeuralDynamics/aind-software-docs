# Build pipelines that run on HPC

A Nextflow pipeline can run the same workflow on Code Ocean, on a SLURM cluster such as the Allen
Institute HPC, and on a single machine with Docker. Each step runs in a container image that every
backend can pull, and the Nextflow configuration chooses the executor and container engine.

This page covers the parts that every such pipeline shares: hosting images on the GitHub Container
Registry (GHCR), releases, backend settings, and running on the Allen Institute HPC. How the
workflow itself is laid out is up to each pipeline. For a complete example, see the
[aind-pophys-pipeline documentation](https://aind-pophys-pipeline.readthedocs.io/en/latest/).

## Container images on GHCR

Each image is published as `ghcr.io/allenneuraldynamics/<image>:<tag>`, built by GitHub Actions
from the pipeline repository's `environment/` folder.

- **Image list.** List the images in a JSON file, such as `images.json`. The build workflow reads
  its keys as a job matrix, so adding an image needs no workflow change.
- **Base image.** Start from `python:<version>-slim-bookworm` and install `git`,
  `ca-certificates` and `procps`. Nextflow reads task metrics with `ps`, which `procps` provides.
- **Build settings.** Build for `linux/amd64` with `provenance: false`, so the image is a single
  manifest whose labels can be read and whose tags can be copied as-is. Log in to `ghcr.io` with
  the workflow's `GITHUB_TOKEN` and give the workflow `packages: write`.
- **Repository link.** Set the label `org.opencontainers.image.source` to the repository URL. It
  links the package to the repository, so the repository's workflows can push to it.
- **Image check.** Before pushing, run each image once in CI: install its library and run
  `pip check`, or call the step's entry point with `--help`.
- **Visibility.** A new GHCR package is private. After its first push, make it public in the
  package settings, so Code Ocean and SLURM clusters can pull it without credentials.

### Tags

| Tag | Built from | Used for |
|---|---|---|
| `dev` | the `dev` branch, when `environment/` changes, or a manual run | development runs and unreleased branches |
| `<version>` | each release | production runs |

The pipeline takes the tag from a `container_tag` parameter and falls back to `PIPELINE_VERSION`
in `nextflow.config`, so a release runs its own images by default. Pass `--container_tag dev` to
run a branch that has not been released. Docker tags must match
`^[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$`; check the resolved tag before building image names from it.

## Releases

Pipelines use the organization's release workflow, described in
[Versioning pipelines](../policies_practices/version_pipelines.md). The pipeline's `release.yml`
calls it on every push to `main`:

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    uses: AllenNeuralDynamics/.github/.github/workflows/release-tag-and-publish-pipeline.yml@main
```

The workflow sets `PIPELINE_VERSION` in `pipeline/nextflow.config`, updates `CHANGELOG.md`,
pushes that commit and a `v<version>` tag to `main`, and creates a GitHub release. Some things
follow from this:

- **Configuration path.** The workflow edits `pipeline/nextflow.config`, so that file must exist
  at that path.
- **Branch protection.** The version commit is pushed to `main` by `github-actions[bot]`, which
  cannot be a ruleset bypass actor. Protect `main` without a pull-request rule, or the push is
  rejected.
- **Release images.** Start the image workflow from the finished release with
  `workflow_run` (`workflows: [<release workflow name>]`, `types: [completed]`, `branches: [main]`), and build or
  promote the images for the version the release wrote. `workflow_run` fires only for workflows on
  the default branch, so `main` must be the default branch, and the first real test of this
  workflow is the first release. Add a `workflow_dispatch` trigger so a failed promotion can be run
  again by hand.
- **Squash commit message.** A `[skip ci]` anywhere in the commit message stops the release. The
  default squash message from `dev` lists earlier version commits, which carry that marker, so
  write a Conventional Commit subject and a short body of your own.

## Backend settings

The workflow stays the same on every backend; only the configuration changes. Each pipeline
chooses the backend with a profile (`-profile slurm`) or a configuration file (`-C`).

| Setting | Code Ocean | SLURM | Single machine |
|---|---|---|---|
| Executor | `awsbatch` | `slurm` | `local` |
| Container engine | Docker | Apptainer, or Singularity | Docker |
| Container options | | `apptainer.autoMounts = true`; `apptainer.pullTimeout = '2h'` | `--platform=linux/amd64` |
| GPU steps | `accelerator 1` and `label 'gpu'` on the process | `--nv`; `clusterOptions` from `GPU_CLUSTER_OPTIONS`, for example `--gres=gpu:a100:1` | `--gpus all` |
| Environment | | `PYTHONNOUSERSITE=1` | |
| Cost tracking | `process.resourceLabels = ['allen-batch-pipeline': '<pipeline name>']` | | |

- Apptainer converts each image to a SIF file on first use. Large images can take longer than
  Nextflow's 20-minute default, hence the two-hour `pullTimeout`.
- Apptainer mounts the user's home directory, so Python in the container would load packages from
  the user's own site-packages. `PYTHONNOUSERSITE=1` turns that off.
- Public buckets such as `s3://aind-open-data` need anonymous access:
  `aws.client.anonymous = true`.

## Run on the Allen Institute HPC

### Before the first run

1. **Software.** Load Java on the login node with `module load java/jdk-21.0.3` and install the
   Nextflow version that the pipeline requires. Apptainer is installed on the compute nodes.
2. **Storage.** Put the work directory, results, image cache and any downloaded inputs on shared
   storage that every node can read, such as `/allen/aind/scratch/$USER/<pipeline>`.
3. **Permissions.** New files under `/allen/aind/scratch` get no permission bits (`ls -l` shows
   `----------+`); access comes from an inherited ACL that does not name the owner. Tools that copy
   files, such as `pip`, then fail with `Permission denied`. Add an inherited owner entry to the
   run folder, and to the repository clone if it is under `/allen`:

   ```bash
   nfs4_setfacl -R -a 'A:fd:OWNER@:rwaDdxtTnNcCoy' /allen/aind/scratch/$USER/<pipeline>
   ```

   In a clone without this entry, files that git rewrites come out unreadable and `git pull`
   fails. `git config core.fileMode false` in the clone also stops git from reporting the mode
   changes.
4. **Images.** Set `NXF_APPTAINER_CACHEDIR` (and `APPTAINER_CACHEDIR`) to a folder on shared
   storage, so each image is pulled once per tag. Pull every image before starting several runs
   that share the cache: runs that pull the same image at the same time can fail with
   `Stale file handle`.

### Submit the head job

Nextflow itself runs as a SLURM job, the head job, which submits each task as its own job.

- **Partition.** Use `aind`, which allows jobs of up to 21 days. Do not use `aind_debug`: it runs
  one job per user at a time, and the head job holds that slot, so its tasks wait forever with
  `QOSMaxJobsPerUserLimit`.
- **Time.** The head job must outlive the whole run; three days covers most runs.
- **Apptainer temporary folder.** Point `APPTAINER_TMPDIR` at node-local storage. Image
  conversion fails on filesystems that reject extended attributes. `$SLURM_JOB_ID` exists only
  inside the job, so set it in the `--wrap` command.
- **GPU.** Ask for a specific GPU model in `GPU_CLUSTER_OPTIONS`. Images built on recent CUDA
  releases need the Turing generation or newer: A100, L40S, H200 and RTX 8000 work; TITAN Xp and
  V100 do not.

```bash
module load java/jdk-21.0.3
export GPU_CLUSTER_OPTIONS='--gres=gpu:a100:1'
export NXF_APPTAINER_CACHEDIR=/allen/aind/scratch/$USER/<pipeline>/apptainer-cache
export APPTAINER_CACHEDIR=$NXF_APPTAINER_CACHEDIR

sbatch --partition=aind --cpus-per-task=4 --mem=8G --time=3-00:00:00 \
    --output=/allen/aind/scratch/$USER/<pipeline>/head-%j.log \
    --wrap 'export APPTAINER_TMPDIR=/scratch/fast/$SLURM_JOB_ID && mkdir -p "$APPTAINER_TMPDIR" && exec nextflow run <pipeline>/main.nf <SLURM profile or configuration> -w /allen/aind/scratch/$USER/<pipeline>/work <run parameters>'
```

Replace the `nextflow run` command with the pipeline's own launch command when it has one.

### Monitor and resume

- The head job's `--output` file shows each task as it is submitted and finishes.
- `squeue -u $USER` lists the tasks, each named `nf-<process>`.
- A failed task's output is in `.command.log` in the work directory that the error names.
- Resubmit with `-resume` from the same launch folder and with the same work directory to continue
  from the last completed tasks.

### Inputs from S3

Nextflow copies S3 inputs into the work directory once per run and reuses the copy with `-resume`.
For a large input, or one used by several runs, download it once and pass the local folder
instead:

```bash
aws s3 sync --no-sign-request s3://aind-open-data/<asset> /allen/aind/scratch/$USER/<pipeline>/inputs/<asset>
```

### Known limits

- Compute nodes need outbound HTTPS to `ghcr.io`, to S3, and to `github.com` when steps install
  code at run time.
- A SIF file cached from the `dev` tag is not refreshed when `dev` moves. Use a new cache folder,
  or remove the cached `dev` image, to run a newer build.
- The work directory holds every input copy and intermediate file. Delete it once the results are
  checked.
