# Which Workflow Do I Follow?

Use this page to find the relevant documentation for your data type. The [Workshop Guide](getting-started.md) covers the full functional connectivity workflow in detail; this page maps other modalities to the same steps.

A **workflow** is the full end-to-end process for a given data type — from raw data to analysis. A **pipeline** refers to a specific processing tool used within that workflow (e.g., fMRIPrep, XCP-D). For pipeline-specific flags, resource requirements, and example commands, see the [Pipelines](pipelines.md) page. All workflows begin with converting raw data to [BIDS](bids.md) format.

## Functional Connectivity (non-infant)

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing | [fMRIPrep](fmriprep.md) |
| Postprocessing | [XCP-D](xcpd.md) |
| Analysis | [Template Matching](template-matching.md), [Precision Mapping](precision.md), [Connectivity Matrices](matrices.md) |

## Local Activation (Task)

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) — ensure task metadata is correctly captured in sidecar JSONs |
| Validate BIDS | [BIDS and BIDS Validation](bids.md) |
| Preprocessing | [fMRIPrep](fmriprep.md) |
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
| Segmentation | [BIBSnet](bibsnet.md), [Testing BIBSnet](bibsnet-testing.md) |
| Preprocessing | [NiBabies](nibabies.md) |

## Non-Human Primate (NHP)

| Workflow Step | Resource |
|---|---|
| DICOM → BIDS | [DICOM to BIDS Conversion](dcm2bids.md) |
| Preprocessing | [NHP Preprocessing](nhp.md) |
| Processing | [NHP 10.5T Pipeline](nhp-pipeline.md) |

## MRS

MRS-specific documentation is currently limited. Workflow documentation will be added in a future update.

## 7T+

7T-specific documentation is currently limited. Workflow documentation will be added in a future update.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
