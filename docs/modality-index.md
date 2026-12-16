# Which Workflow Do I Follow?

Use this page to find the relevant documentation for your data type. The [Workshop Guide](getting-started.md) covers the full functional connectivity workflow in detail; this page maps other modalities to the same steps.

## Functional Connectivity

| Step | Resource |
|---|---|
| Connect to MSI | [Getting Connected](connect.md) |
| Data transfer | [Data Transfer](transfer.md), [Naxos/CMRR Servers](naxos.md) |
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing | [Pipelines](pipelines.md) — fMRIPrep (adults/children), NiBabies (infants) |
| Postprocessing | [Pipelines](pipelines.md) — XCP-D |
| QC | [BrainSwipes](brainswipes.md), [Processing Status](status.md), [Error Query](error_query.md) |
| Analysis | [Template Matching](template-matching.md), [Precision Mapping](precision.md), [Connectivity Matrices](matrices.md) |

## Task fMRI

Task fMRI follows the same pipeline as functional connectivity with a few additional considerations.

| Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) — ensure task metadata is correctly captured in sidecar JSONs |
| Respiration filtering | [Respiratory Filter Parameters](resp-rate.md) |
| Preprocessing | [Pipelines](pipelines.md) — fMRIPrep |
| Postprocessing | [Pipelines](pipelines.md) — XCP-D |
| Motion QC | [Analyzing Motion Regressors](motion-regressor.md) |

## Infant fMRI

| Step | Resource |
|---|---|
| Preprocessing QA | [Infant Preprocessing QA](infant-preproc.md) |
| Preprocessing | [Infant Pipeline](infant-doc.md), [DCAN-Infant Templates & Atlases](dcan-infant-templates.md) |
| Segmentation testing | [Testing BIBSnet](bibsnet-testing.md) |
| QC | [Infant Quality Assessment](infant-qa.md) |

## Non-Human Primate (NHP)

| Step | Resource |
|---|---|
| Data preparation | [NHP Preprocessing](nhp.md) |
| Processing | [Pipelines](pipelines.md) — NHP 10.5T section |

## DWI

DWI-specific documentation is currently limited. For general BIDS conversion and MSI setup, follow the shared steps above. Pipeline-specific guidance will be added in a future update.

## MRS

MRS-specific documentation is currently limited. Pipeline-specific guidance will be added in a future update.

## 7T+

7T-specific documentation is currently limited. Pipeline-specific guidance will be added in a future update.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
