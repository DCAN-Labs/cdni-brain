# Tier 1 Storage

Tier 1 is MSI's high-performance filesystem for active research data. It includes user home directories, project spaces, and Global Scratch.

For current Tier 1 allocations, quotas, paths, snapshots, and storage policies, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).

Within CDNI, it is especially important to keep the `faird` share organized because it is commonly used by new users and outside collaborators.

The only data stored on Tier 1 should generally be data that is actively being used. If you want to store more than 1 TB of data, or more than 500 GB of data on `faird`, please fill out this [storage request form](https://docs.google.com/forms/d/e/1FAIpQLSd1QI_Hmi3khwITVctnaDJYY2M1NegsAWYPR6AXoodUCrrpZw/viewform?usp=sf_link).

!!! warning "ABCD/ABCC Data — Do Not Store on Tier 1"
    Outputs using ABCD/ABCC data **cannot be stored on Tier 1**. These spaces are not under the UMN ABCD designated user credentials (DUC), which is required to access ABCD data. All ABCD outputs must either be stored on the `cdni-nih-bdc` share, or processed in `tmp` space and synced to S3.

## CDNI PI Groups

CDNI researchers may have access to different MSI project groups depending on their PI and project. Slurm scheduling priority can also be influenced by resource availability and group fairshare. For general information about MSI job scheduling and resource availability, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html). These are the current PI groups within CDNI:

- Rick Betzel: `rbetzel`
- Damien Fair: `faird`
- Eric Feczko: `feczk001`
- Jesse Kowalski: `kowal225`
- Bart Larsen: `bart`
- Oscar Miranda-Dominguez: `miran045`
- Julia Moser: `moser297`
- Steve Nelson: `smnelson`
- Anita Randolph: `rando149`
- Brenden Tervo-Clemmens: `btervocl`

## Directory Structure

Within CDNI, project shares generally follow a directory structure similar to the example below. This organization contains CDNI-specific conventions within MSI's standard project space:

```
|--projects
    |--standard
       |--<group>
          |--shared
             |--code
                |--external
                    |--pipelines
                    |--utilities
                    |--analysis
                    |--envs
                |--internal
                    |--same subdirs as external
             |--projects
             |--data
          |--<old_home_dirs>
```

For MSI's general project-space and shared-directory structure, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).

- If you are working on something that other CDNI members may need to access, use the appropriate shared project location rather than your private home directory.
- MSI home directories are intended for personal configuration, source code, and smaller working files. Shared research data should generally be stored in the appropriate project space.

## Quotas

When planning a CDNI processing workflow, it is useful to estimate the total storage impact of your inputs and outputs before processing a full dataset. You can check the size of an input or output directory with:

```bash
du -sh --total /input/or/output/path
```

Query Tier 1 quota usage for a group with:

```bash
groupquota -g <groupname>
```

## Scratch Space

Global Scratch is MSI's temporary high-performance storage space for short-lived job data, staging, and intermediate outputs. It should not be used for long-term or irreplaceable data. Data in Global Scratch that is older than 30 days is automatically deleted, and Global Scratch is not protected by snapshots or backups.

For current paths, quotas, retention policies, and recommended usage, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).

Query Global Scratch quota usage for a group with:

```bash
groupquota -r -g <groupname>
```

## Shared Data & Data Tracking

Please check the [Data Location Google Sheet](https://docs.google.com/spreadsheets/u/0/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit) to see if the data you are interested in is already in a bucket that you can request access to.

- For CDNI data being stored on Tier 1, document the dataset description, dataset location, dataset size, primary owner, and estimated start and end date in the [Tier 1 Tab of our Data Location Google Sheet](https://docs.google.com/spreadsheets/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit#gid=870411543).
- For CDNI data being stored on S3, document the bucket name, dataset description, location, bucket owner, and users with access in the [Tier 2 tab of the same sheet](https://docs.google.com/spreadsheets/u/0/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit).
- For backup and versioning procedures, see the [Backup and Versioning PowerPoint Presentation](https://docs.google.com/presentation/d/1UiXIvrsQNqVTgAtFib7Lvk2wOdcRSPTcUfG1zme4fqs/edit#slide=id.g149c53b2342_0_205).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
