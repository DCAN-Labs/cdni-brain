# Getting Started: MRI Data Workshop

This guide follows the CDNI MRI Data Handling and Preprocessing Workshop curriculum. It is intended for new lab members who need to get up and running on MSI and begin processing neuroimaging data.

**No prerequisites required.** By the end of this guide you will be able to convert raw DICOM data to BIDS format, preprocess it on MSI using a standard pipeline, and perform quality control on the outputs.

---

## MSI, Command Line, and Bash Basics

### Module 1: Setup and MSI Access

Get onto MSI and understand how it's organized.

- [MSI Login and Access](connect.md) — VPN, Duo, logging in
- [Setting Your Bashrc](bashrc.md) — configure your `.bashrc` for CDNI workflows (umask, s3policy_bin path, file permissions)
- [Modules](modules.md) — loading and managing software modules on MSI

**Goals:** Enable Duo, connect via VPN, log in to MSI, set your `.bashrc`, load a module.

### Module 2: Command Line Basics

Navigate and manage files from the terminal. New to the command line? Start with [Andy's Brain Book Unix Tutorial](https://andysbrainbook.readthedocs.io/en/latest/unix/Unix_Intro.html).

- [Tier 1 Project Space](storage.md) — access, quotas, best practices
- [Directory Structure](directory-structure.md) — how MSI storage is organized (home, project, scratch)
- [Miniconda Environments](miniconda.md) — activating and managing conda environments
- [MSI Tips & Tricks](roadblocks.md) — common command-line patterns used in CDNI

**Goals:** Explore your home directory, explore the directory structure, understand shared project/group structure, create/read/edit/delete files.

### Module 3: S3 (Tier 2 Storage)

Work with MSI's object storage system.

- [S3 Basics](s3.md) — navigating and interacting with S3, reset S3 credentials
- [Buckets](buckets.md) — quotas, creating buckets, S3 policies, access
- [s3cmd Commands](transfer.md#syncing-data-to-and-from-s3-buckets) — common commands and usage

**Goals:** Find your S3 credentials, create a bucket, upload a file, grant access to a collaborator.

### Module 4: SLURM and Computing Environments

Submit and manage jobs on the cluster.

- [Nodes and Partitions](partitions.md) — choosing the right partition, interactive sessions (`srun`)
- [Resource Optimization](optimizing.md) — fairshare, rightsizing jobs
- [Slurm Commands](slurm.md) — `sbatch`, `squeue`, `scancel`, `scontrol`
- [Slurm Jobs](slurm-params.md) — job parameters, resource requests

**Goals:** Submit a batch job, grab an interactive session, understand partitions, check fairshare.

---

## Transfer, Convert, and Validate MRI Data

### Module 5: Data Transfer and DICOM Handling

Move data from the scanner to MSI.

- [The MRI Data Journey](data_journey.md) — an overview of the MRI data journey (DICOM → NIfTI → BIDS)
- [Neuroimaging Data Terminology and Basics](data_terms.md)
- [CMRR Servers](naxos.md) — CMRR VPN, navigating CMRR servers, finding scan data on NAXOS
- [Data Transfer](transfer.md) — transferring data to Tier 1 and S3
- [DICOMs: Visualization and Metadata](data_terms.md#dicom) — inspecting DICOM headers, viewing with ITK-SNAP

**Goals:** Transfer DICOM data from NAXOS to Tier 1 and S3, visualize a DICOM file, read DICOM header info.

### Module 6: BIDS Conversion

Convert raw data to the community standard format.

- [BIDS Standard](bids.md) — BIDS specification, validation
- [DICOM to NIfTI](dcm2bids.md#dcm2niix) — dcm2niix conversion
- [NIfTIs](data_terms.md#nifti) — visualization, JSON sidecars
- [dcm2bids](dcm2bids.md#dcm2bids) — usage and config files
- [BIDS Validation](bids.md) — easy validator, CuBIDS, common errors

**Goals:** Convert a DICOM to NIfTI, create a `dcm2bids` config file, inspect a JSON sidecar, validate a BIDS dataset.

### Module 7: cdniproc

Automate DICOM to BIDS conversion using CDNI's in-house tool.

- [cdniproc](cdniproc.md) — automating DICOM to BIDS conversion

**Goals:** Run cdniproc on a dataset, review outputs.

### Module 8: Pipelines (Which Do I Use?)

Choose the right pipeline for your data.

- [Adult](pipelines.md#1-fmriprep) — fMRIPrep for children (≥4 yr) and adults
- [Infant](pipelines.md#2-infant-fmriprep-aka-nibabies) — NiBabies and DCAN Infant for infants (0–2 yr)
- [Non-Human Primate](pipelines.md#5-nhp-105t-abcd-bids-synth) — NHP 10.5T ABCD BIDS Synth
- [Task vs Rest](pipelines.md#8-task-pipeline) — task pipeline vs resting-state processing
- 3T vs 7T+

**Goals:** Identify the correct pipeline for a given dataset, understand key differences between pipelines.

---

## Preprocess MRI Data

### Module 9: Anatomical Data

Surface reconstruction and segmentation.

- [Processing Pipelines](pipelines.md) — overview of all pipelines and when to use each
- [Neuroimaging Software](workbench.md) — exploring segmented T1w with Workbench and Freeview

**Goals:** Submit a `recon-all` job, explore a segmented T1w, recognize common surface reconstruction errors.

### Module 10: Functional Data — NORDIC, IntendedFors, and Organization

Prepare functional data before running a pipeline.

- [NORDIC Denoising](nordic.md) — running NORDIC on the command line and via `sbatch`
- [MRI De-Identification](deidentification.md) — defacing and PHI removal

**Goals:** Run NORDIC denoising, run IntendedFor scripts, sync data to S3 in the recommended structure.

### Module 11: Preprocessing with fMRIPrep

Run the main preprocessing pipeline.

- [Processing Pipelines](pipelines.md) — fMRIPrep, NiBabies, XCP-D flags and resource recommendations
- [Best Practices](processing-sop.md) — CDNI processing SOPs
- [S3 Pipeline Wrappers](wrappers.md) — running pipelines against S3-stored data

**Pipeline selection:**

| Population | Preprocessing | Post-processing |
|---|---|---|
| Infants (0–2 yr) | NiBabies (infant-fMRIPrep) | XCP-D |
| Children (≥4 yr) and adults | fMRIPrep | XCP-D |
| Legacy data | ABCD-BIDS | XCP-D |

**Goals:** Submit an fMRIPrep or NiBabies job, review the output HTML report.

### Module 12: Infant Processing — BIBSnet

Segmentation for infant data.

- [Infant Pipeline](infant-doc.md) — BIBSnet, infant-fMRIPrep, corrected segmentation workflow
- [Testing BIBSnet](bibsnet-testing.md)

**Goals:** Run a BIBSnet job, identify the correct segmentation file, get a corrected seg back into native space.

### Module 13: XCP-D Post-Processing

Functional connectivity processing after fMRIPrep.

- [Processing Pipelines](pipelines.md#xcp-d) — XCP-D flags, smoothing warning, reviewing the executive summary

**Goals:** Run XCP-D on fMRIPrep outputs, review the executive summary.

---

## After Processing

Once pipelines have finished, the following steps are typically performed:

- [File Mapper](filemapper.md) — reorganize pipeline outputs
- [Processing Status](status.md) — track which subjects have completed processing
- [Error Query](error_query.md) — search `.err` files for common failures
- [BrainSwipes](brainswipes.md) — visual quality control
- [Infant Quality Assessment](infant-qa.md) — QC for infant outputs
- [Analyzing Motion Regressors](motion-regressor.md)

---

For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
