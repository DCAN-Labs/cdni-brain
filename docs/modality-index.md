# Which Workflow Do I Follow?

Use this page to find the relevant documentation for your data type. The [Workshop Guide](getting-started.md) covers the full functional connectivity workflow in detail; this page maps other modalities to the same steps.

A **workflow** is the full end-to-end process for a given data type — from raw data to analysis. A **pipeline** refers to a specific processing tool used within that workflow (e.g., fMRIPrep, XCP-D). For pipeline-specific flags, resource requirements, and example commands, see the [Pipelines](pipelines.md) page. All workflows begin with converting raw data to [BIDS](bids.md) format.

## Functional Connectivity

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Data transfer | [Data Transfer](transfer.md), [Naxos/CMRR Servers](naxos.md) |
| Preprocessing | [fMRIPrep](fmriprep.md) (adults/children), [NiBabies](nibabies.md) (infants) |
| Postprocessing | [XCP-D](xcpd.md) |
| QC | [BrainSwipes](brainswipes.md), [Processing Status](status.md), [Error Query](error_query.md) |
| Analysis | [Template Matching](template-matching.md), [Precision Mapping](precision.md), [Connectivity Matrices](matrices.md) |

## Local Activation (Task)

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) — ensure task metadata is correctly captured in sidecar JSONs |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Respiration filtering | [Respiratory Filter Parameters](resp-rate.md) |
| Preprocessing | [fMRIPrep](fmriprep.md) |
| Motion QC | [Analyzing Motion Regressors](motion-regressor.md) |
| Analysis | [Task Pipeline](task-pipeline.md) — first level analysis |

## DWI

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing | QSIprep — documentation will be added in a future update |
| Postprocessing | QSIRecon — documentation will be added in a future update |

## Infant fMRI

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing QA | [Infant Preprocessing QA](infant-preproc.md) |
| Preprocessing | [NiBabies](nibabies.md), [ABCD Infant ABCD BIDS Pipeline](abcd-infant-abcd-bids-pipeline.md), [DCAN-Infant Templates & Atlases](dcan-infant-templates.md) |
| Segmentation | [BIBSnet](bibsnet.md), [Testing BIBSnet](bibsnet-testing.md) |
| QC | [Infant Quality Assessment](infant-qa.md) |

## Non-Human Primate (NHP)

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Data preparation | [NHP Preprocessing](nhp.md) |
| Processing | [NHP 10.5T Pipeline](nhp-pipeline.md) |

## MRS

MRS-specific documentation is currently limited. Workflow documentation will be added in a future update.

## 7T+

7T-specific documentation is currently limited. Workflow documentation will be added in a future update.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
