# DCAN Infant Pipeline

[infant-abcd-bids-pipeline GitHub](https://github.com/DCAN-Labs/infant-abcd-bids-pipeline)

This fMRI minimal preprocessing pipeline is based on Washington University's HCP Pipeline. Many changes were made to accommodate the differences in the developing brain of infants. For a more in-depth description of the pipeline, see the [Infant Pipeline page](abcd-infant-abcd-bids-pipeline.md).

Notable differences from the adult pipeline:

- **Skull Stripping** — uses ANTs SyN registration; requires a T2w for skull stripping because CSF intensity is better detected in T2w images.
- **Segmentation** — uses ANTs JointFusion; can use either T1w or T2w depending on quality (default is T1w).
- **Surface Reconstruction** — modified FreeSurfer steps: no hires, aseg generated from JLF, class means adjusted to fit T1w contrasts.

Overview: fMRI → anatomical registration (no boundary-based registration; uses T2w to align). Running PreFreeSurfer, FreeSurfer, and PostFreeSurfer stages pre-processes anatomical images. Following with FMRIVolume and FMRISurface pre-processes functional images.

## Preferred flags

- `--freesurfer-license` — if using Docker or Singularity, acquire and provide your own FreeSurfer license via [this form](https://surfer.nmr.mgh.harvard.edu/registration.html).
- `--participant-label` — optional list of participant IDs to run. Does not include the `sub-` prefix.
- `--session-id` — filter input dataset by session ID. Does not include `ses-`.
- `--hyper-normalization-method` — intensity profile method for the hyper-normalization step in FreeSurfer: `ADULT_GM_IP`, `ROI_IPS`, or `NONE`. Default: `ADULT_GM_IP`.
- `--ncpus` — number of cores for concurrent processing. Warning: causes ANTs and FreeSurfer to produce non-deterministic results.
- `--stage` — specify a subset of stages to run. Valid stage names: `PreFreeSurfer`, `FreeSurfer`, `PostFreeSurfer`, `FMRIVolume`, `FMRISurface`, `DCANBOLDProcessing`, `ExecutiveSummary`, `CustomClean`.

For further information on DCAN Infant Pipeline flags, see the [Infant Pipeline page](abcd-infant-abcd-bids-pipeline.md#pipeline-optional-flags-and-example).

If an error is encountered, see the [troubleshooting page](troubleshooting.md#infant-abcd-bids-pipeline-dcan-infant-pipeline).

## Example command

```
singularity run --cleanenv \
-e \
-B ${data_dir}:/bids_input \ 
-B ${OUTPUT_DIR}:/output \
-B ${FS_LICENSE}/license.txt:${lic_loc} \
-B ${TEMPLATE_BIND}:/opt/pipeline/global/templates \ 
${infant_abcd_bids_pipeline} \ 
--freesurfer-license ${lic_loc} \ 
--participant-label ${subj_id} \ 
--session-id ${ses_id} \
--hyper-normalization-method ${HNM} \ 
--ncpus ${NCPUS} \
/bids_input \ 
/output
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
