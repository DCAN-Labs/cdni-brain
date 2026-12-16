# Which Workflow Do I Follow?

Use this page to find the relevant documentation for your data type. The [Workshop Guide](getting-started.md) covers the full functional connectivity workflow in detail; this page maps other modalities to the same steps.

A **workflow** is the full end-to-end process for a given data type — from raw data to analysis. A **pipeline** refers to a specific processing tool used within that workflow (e.g., fMRIPrep, XCP-D). All workflows begin with converting raw data to [BIDS](bids.md) format.

## Functional Connectivity

| Workflow Step | Tool / Resource |
|---|---|
| Connect to MSI | [Getting Connected](connect.md) |
| Data transfer | [Data Transfer](transfer.md), [Naxos/CMRR Servers](naxos.md) |
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing pipeline | [fMRIPrep](pipelines.md#fmriprep) (adults/children), [NiBabies](pipelines.md#nibabies) (infants) |
| Postprocessing pipeline | [XCP-D](pipelines.md#xcp-d) |
| QC | [BrainSwipes](brainswipes.md), [Processing Status](status.md), [Error Query](error_query.md) |
| Analysis | [Template Matching](template-matching.md), [Precision Mapping](precision.md), [Connectivity Matrices](matrices.md) |

## Local Activation (Task)

| Workflow Step | Tool / Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) — ensure task metadata is correctly captured in sidecar JSONs |
| Respiration filtering | [Respiratory Filter Parameters](resp-rate.md) |
| Preprocessing pipeline | [fMRIPrep](pipelines.md#fmriprep) |
| Motion QC | [Analyzing Motion Regressors](motion-regressor.md) |
| Analysis | First level analysis — documentation will be added in a future update |

## DWI

| Workflow Step | Tool / Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing pipeline | QSIprep — documentation will be added in a future update |
| Postprocessing pipeline | QSIRecon — documentation will be added in a future update |

## Infant fMRI

| Workflow Step | Tool / Resource |
|---|---|
| Preprocessing QA | [Infant Preprocessing QA](infant-preproc.md) |
| Preprocessing pipeline | [NiBabies / DCAN Infant](abcd-infant-abcd-bids-pipeline.md), [DCAN-Infant Templates & Atlases](dcan-infant-templates.md) |
| Segmentation testing | [Testing BIBSnet](bibsnet-testing.md) |
| QC | [Infant Quality Assessment](infant-qa.md) |

## Non-Human Primate (NHP)

| Workflow Step | Tool / Resource |
|---|---|
| Data preparation | [NHP Preprocessing](nhp.md) |
| Processing pipeline | [Pipelines](pipelines.md) — NHP 10.5T section |

## MRS

MRS-specific documentation is currently limited. Workflow documentation will be added in a future update.

## 7T+

7T-specific documentation is currently limited. Workflow documentation will be added in a future update.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
