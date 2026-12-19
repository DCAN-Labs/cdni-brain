# BIDS

[BIDS](https://bids-specification.readthedocs.io/en/stable/introduction.html) is a standard directory structure and filenaming convention used in MRI research. It stands for Brain Imaging Data Structure. The BIDS standard allows researchers and practitioners to easily navigate and understand the contents of the dataset by providing a consistent organization of the data. When we [convert DICOMs to NIfTIs](dcm2bids.md), we also rename the files to be in the BIDS standard, as this is what most pipelines and tools will expect. When we have converted a subjects raw data to NIfTIs in this format, we will refer to that data as the BIDS data. Processing pipeline outputs are also BIDS valid, although we normally just refer to them as derivatives.

We encourage all CDNI users to implement BIDS standard in their neuroimaging data. Read more about the BIDS standard [here](https://bids.neuroimaging.io/getting_started/index.html).

Below is an example BIDS directory structure for a participant in the ABCD study. Your dataset's structure may differ depending on the modalities collected and the naming conventions used during conversion.

```
|--dataset_description.json
|--README
|--CHANGES
|--participants.tsv
|--task-(MID|nback|rest|SST)_bold.json
|--sub-SUBID
   |--ses-SESID
      |--anat
         |--sub-SUBID_ses-SESID(_rec-normalized)_(T1w|T2w).json
         |--sub-SUBID_ses-SESID(_rec-normalized)_(T1w|T2w).nii.gz
      |--dwi
         |--sub-SUBID_ses-SESID_dwi.bval
         |--sub-SUBID_ses-SESID_dwi.bvec
         |--sub-SUBID_ses-SESID_dwi.json
         |--sub-SUBID_ses-SESID_dwi.nii.gz
      |--fmap
         |--sub-SUBID_ses-SESID_(acq-dwi_)dir-(AP|PA)_run-0#_epi.json
         |--sub-SUBID_ses-SESID_(acq-dwi_)dir-(AP|PA)_run-0#_epi.nii.gz
      |--func
         |--sub-SUBID_ses-SESID_task-(MID|nback|rest|SST)_run-0#_bold.json
         |--sub-SUBID_ses-SESID_task-(MID|nback|rest|SST)_run-0#_bold.nii.gz
```

## BIDS Validation 

Use this [BIDS Validator](https://bids-standard.github.io/bids-validator/) to quickly check a dataset. 

## Common reasons why BIDS validation fails

        - `IntendedFor` sidecar JSON fields missing

        - BIDS flags out of order in the file names

        - Missing parameters in sidecar jsons

        - Subject session directories have a different naming scheme than the files
        
## CuBIDS (Curation of BIDS)

[CuBIDS](https://cubids.readthedocs.io/) is "a workflow and software package designed to facilitate reproducible curation of neuroimaging [BIDS](https://bids-specification.readthedocs.io/) datasets." 

Before running validation or making large copies of BIDS datasets, confirm that the data are stored in an appropriate MSI location. See the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html) for current project-space, scratch, and Tier 2 guidance.

CuBIDS is used to check BIDS validity and inspect whether acquisition parameters are consistent with what you expect for the dataset.

For larger datasets or other compute-intensive CuBIDS workflows, run the commands on an MSI compute node rather than directly on a login node. For current guidance on interactive jobs and batch jobs, see the [MSI Interactive HPC documentation](https://userdocs.msi.umn.edu/compute/interactive_compute.html) and [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

1. Here's how to load the CuBIDS environment: 

    - Load lab-wide miniconda3 environment: 

        `source /projects/standard/faird/shared/code/external/envs/miniconda3/load_miniconda3.sh`

        - This ensures that you have all of the proper packages installed to run CuBIDS.

    - Activate CuBIDS environment

        `conda activate cubids`

    - If this method did not work, see CuBIDS documentation [here](https://cubids.readthedocs.io/en/latest/installation.html).

2. Run CuBIDS on your dataset:

    - Validation: `cubids-validate --sequential /bids/directory/path/ /output/path/with-prefix-at-the-end`

        - To determine if your file-naming and directory structure is proper BIDS

        - To determine if any BIDS required files or metadata fields are missing.

        - The sequential flag treats all subjects as its own BIDS dataset. You won’t see errors about subjects having differing sessions or parameters, which can be good or bad depending on what the data is.

        - Note: the `/bids/directory/path/` is the full path to the BIDS data set directory containing your subjects. The `/output/path/with-prefix-at-the-end` is the full path to the CuBIDS validate output file, which will have a prefix at the end. The recommended prefix to use is the date and the study as CuBIDS validate may need to be run many times.

    - Group: `cubids-group /bids/directory/path/ /output/path/with-prefix-at-the-end`

        - To group files according to acquisition, and therefore, confirming the data was acquired how you expected.

        - To make sure all fieldmaps have IntendedFors and that all bold runs have fieldmaps paired with them for distortion correction.

        - Note: the `/bids/directory/path/` is the full path to the BIDS data set directory containing your subjects. The `/output/path/with-prefix-at-the-end` is the full path to the CuBIDS group output file, which will have a prefix at the end. The recommended prefix to use is the date and the study as CuBIDS group may need to be run many times.

    - `add-nifti-info` can be used in the same manner as `group` to add information contained in the niFti file headers to the sidecar JSONs. `add-nifti-info` won't duplicate nifti header information in sidecar files if that information already exists.

    - Note: `/output/path/with-prefix-at-the-end` can be any path that already exists that you want CuBIDS to output it’s findings to. You need to make sure this directory exists prior to running CuBIDS. You can also specify any prefix you want to identify that specific run of `cubids-validate` or `cubids-group`. Ex: `2022-10-04` (CuBIDS automatically adds a separating character.

    - For more information on CuBIDs and running it, see the documentation [here](https://cubids.readthedocs.io/en/latest/index.html).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
