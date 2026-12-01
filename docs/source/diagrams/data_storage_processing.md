# Data Storage and Processing

## Code Ocean pipeline

Raw data lands in S3 as a single data asset that carries its `aind-data-schema`
metadata, with all of a session's modalities associated with one object.
Processing pipelines are modality-specific — each pipeline processes a single
modality. A pipeline outputs an NWB file along with `aind-data-schema` metadata,
including processing metrics and quality control artifacts and metrics. Once the
outputs have been QC'd, they can be combined into a final NWB file with its
associated metadata.

Metadata is carried forward whole, not split by modality or processing pipeline. A derived asset produced from a single raw asset keeps that asset's `subject`, `procedures`, `instrument` and `acquisition` metadata unchanged and in full, including anything that describes data the pipeline did not process. Its `processing` and `quality_control` hold whatever the input asset already had plus what the pipeline added and the input asset itself is not modified. Only `data_description` is rewritten, and its `modalities` field lists just what that pipeline processed (for example, only `fib` on the fiber photometry asset from a session that also recorded behavior). Assets that combine several acquisitions or subjects follow different rules: see [Derived metadata](https://aind-data-schema.readthedocs.io/en/latest/inheritance.html) in the `aind-data-schema` docs.

Each pipeline wraps modality- and platform-specific libraries that handle the
underlying data processing, quality control, and NWB packaging.

### Common libraries

[aind-nwb-utils](https://github.com/AllenNeuralDynamics/aind-nwb-utils) : NWB File packaging manager.

[aind-metadata-manger](https://github.com/AllenNeuralDynamics/aind-metadata-manager) : Manages metadata generated in in each step of the pipeline and will output a complete, valid `aind-data-schema` metadata files at the end of the pipeline.

There are other tools but are common to modality / platform and not mentioned here.

![Code Ocean pipeline diagram](mid_level/codeocean_pipeline_diagram.svg)



## Quality control

Each pipeline produces quality control artifacts and metrics alongside its
processed outputs, captured in the asset's `aind-data-schema` metadata. These are
surfaced through the QC poratal where viewers can view and annotate their data assets.
data assets. The portal pulls QC metadata from the document database and displays
the corresponding reference figures from the Code Ocean data assets.

Reviewers use the portal to evaluate metrics marked `PENDING`, supporting AIND's
two-step quality control process: first assessing whether an asset's data is
suitable for analysis, then evaluating individual components (such as neurons)
within the asset for usability.

### Common libraries

[QC portal](https://github.com/AllenNeuralDynamics/aind-qc-portal) : A web application for viewing and annotating quality control metadata for AIND data assets.

![QC diagram](mid_level/QC.drawio.svg)

