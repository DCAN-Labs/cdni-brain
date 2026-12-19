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

---

## General Processing Workflow

Below are steps that should be followed in order to ensure your processing efforts go as smoothly as possible.

1. Determine where your data is and if you need to transfer it to a new location.
    - If your data is large on the MSI, it should be stored on the [s3](s3.md). To make this determination, see [here](storage.md).
    - If your data is on another system (not MSI), you will need to transfer it. See [here](transfer.md) to determine the best method for your dataset.

2. Once your data is on the MSI, determine if has been (properly) converted to BIDS.
    - Even if the person that provided the data to you says it has been successfully converted to BIDS, you should run [CuBIDS](bids.md) on the dataset.
    - If you're starting with DICOMs, see [here](dcm2bids.md) for BIDS conversion tips.
    - If you have NIfTI files that are not BIDS-compliant, you will more than likely have to write a script to finish the conversion.

3. Create a working directory in the project folder for the share you intend to work on. This is where you will put your job wrappers, logs, and status updates. Make sure to name the folder intelligently based on the study and codebase you are running.
    - Make sure to check the `groupquota` to ensure there's room for your process using this command: `groupquota -g share_name`
    - Do not put ABCD information of any kind on `faird`.

4. Copy the respective [SLURM wrapper](wrappers.md) into your working directory and make adjustments for your data location and codebase.
    - As you make your edits, you will need to test that it works. Instructions on modifying the script and testing are [here](wrappers.md).
    - Note: it is possible that a wrapper does not exist for your codebase already, and you will have to adapt a current one to fit your needs.

5. Estimate the space and resources needed for your outputs by running the codebase you intend to run on all subjects on a small sample (3-5 subjects) first.
    - For more information, see [Data Storage/Tracking](storage.md) and [Resource Optimization](optimizing.md). Adjust the resources for your jobs accordingly.

6. Submit the rest of your jobs.
    - Follow [Optimizing Your SLURM Queue](optimizing.md)

7. Determine which subjects have been processed successfully.
    - If you are using ABCD-BIDS, you can check the status using [our audit](status.md)
    - You can use the [error query scripts](error_query.md) to determine which subjects ran into errors.

8. Re-run the "easy to fix" errors. These include: s3 quota errors, timeouts, and out of memory errors.
    - Note: it is advisable to create a new `output_logs` and `run folder` each time you submit a new batch of subjects. This will greatly improve your troubleshooting experience.

9. Determine which subjects have been processed successfully. (Yes, again.)

10. Rank the remaining failed subjects' errors by percentage of total subjects.
    - If none of the errors are greater than 10%, ask the people who want the data processed if they want you to dig into the more difficult errors. This usually depends greatly on the size of the study.

11. Create a descriptive tracking document of your subject counts.
    - Successfully processed
    - Failed processing categorized by why they failed
    - Ideally, all the subjects left to process will be due to bad data, but that rarely actually occurs.

12. Archive your work directory.
    - Sync your working directly up to an s3 bucket that you maintain with all of your working directories.
    - It is recommended to sync at least the template file (or an example run script) along with a list of the successfully processed subjects and the failed subjects with why they failed.
    - Someone will ask you questions later, and this will be where your answers are.

13. Add your dataset to the [data tracking sheet](https://docs.google.com/spreadsheets/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit#gid=0).

## Analysis Workflow

**Smoothing**

- Assuming you are using XCP-D outputs for analysis, it is highly recommended to **not** use the smoothed outputs and instead use the unsmoothed outputs (`desc-denoised` for XCP-D versions 0.8.0 and up).
- It is generally best practice to wait as long as you can in the processing/analysis workflow to smooth your data. The [cifti-connectivity](cifti-matrix.md) tool (and other tools which incorporate it) facilitate this, by providing options to apply smoothing as a "step 0" when making functional connectivity matrices.
- If spatially smoothing data, a kernel size (in FWHM) equal to the voxel size is recommended as a baseline, though use cases will vary.

## Tracking

If you like to use Basecamp to track your tasks, here is a recommended workflow for tracking your progress using the card tables feature:

1. Create a Basecamp data processing card for the study you are processing with the codebase you are using [here](https://3.basecamp.com/5032058/buckets/32547817/card_tables/6094386297). We also recommend doing this for analysis and transfers.
    ![Processing Card](img/processing_card.png)

2. Add steps to your card, including everything you intend to do within this list as it applies to your codebase and study.
    ![Processing Card to Show Steps](img/processing_card_details.png)

3. If you add more datasets to the s3, please make sure to update the [tracking sheet.](https://docs.google.com/spreadsheets/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit#gid=0)

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
