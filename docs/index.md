# CDNI's Brain

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.8161443.svg)](https://doi.org/10.5281/zenodo.8161443)

This handbook documents tools, workflows, and resources used by the **Center for Developmental NeuroImaging (CDNI)**. It covers CDNI-specific MSI workflows, data processing pipelines, coding practices, analysis tools, and lab resources.

For general MSI access, storage, and software, refer to the [MSI User Documentation](https://userdocs.msi.umn.edu/). The MSI pages here focus on CDNI-specific practices only.

## Getting Started

**New to the lab?** Follow the [Workshop Guide](getting-started.md) — a structured 3-week curriculum covering MSI setup, BIDS conversion, and preprocessing pipelines. No prerequisites required.

**Running a pipeline?** Go to [Processing](pipelines.md).

**Something broke?** See [Troubleshooting](troubleshooting.md).

## What's in This Handbook

| Section | Description |
|---|---|
| [MSI](msi-login.md) | CDNI-specific MSI workflows and storage |
| [SLURM](slurm.md) | Job scheduling and resource optimization |
| [Software](vscode.md) | Dev tools, environments, and containers |
| [GitHub](github-quick-guide.md) | Version control setup and best practices |
| [Neuroimaging Data](datatypes.md) | MRI data types, DICOM to BIDS conversion |
| [Before Processing](nordic.md) | Denoising, de-identification, NHP prep |
| [Processing](pipelines.md) | fMRIPrep, NiBabies, ABCD-BIDS, XCP-D |
| [After Processing](filemapper.md) | File mapping, error queries, QA |
| [Troubleshooting](troubleshooting.md) | Pipeline debugging and support |
| [Quality Control](brainswipes.md) | BrainSwipes and QC workflows |
| [Analysis Tools](bwas.md) | BWAS, seed maps, f-conn, and more |
| [Data Uploads & Transfer](uploads.md) | Moving data within and outside MSI |
| [Plotting Tools](figure-maker.md) | Figure maker, connectivity matrices |
| [Segmentation Model](nnunet.md) | nnUNet training and inference |
| [Synthetic MRI](mr-image-translation.md) | MR image translation |
| [Lab Resources](basecamp.md) | Basecamp, courses, PHI guidance |

For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
