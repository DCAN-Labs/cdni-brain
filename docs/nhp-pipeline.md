# NHP 10.5T ABCD BIDS Synth

[NHP ABCD BIDS Synth GitHub](https://github.com/DCAN-Labs/nhp-abcd-bids-pipeline-synth)

This pipeline is for processing macaque data collected from a 10.5T scanner from the zlab. Before running the pipeline, check the [NHP Preprocessing page](nhp.md) for preprocessing steps to prepare the data. This pipeline uses a fork of the original NHP ABCD BIDS pipeline that incorporates synth distortion correction for use with the 10.5T data. Read more about synth distortion [here](https://pubmed.ncbi.nlm.nih.gov/37023632/).

## Preferred flags

- `--bandstop 12 18` — parameters for motion regressor band-stop filter for monkeys from mid-2021 onwards, who had their respiratory rate controlled at 15 bpm.
- `--t1-reg-method ANTS_NO_INTERMEDIATE` — registers T1w directly to reference using antsRegistrationSyN
- `--hyper-normalization-method ROI_IPS` — adjusts the intensity profile of each ROI (GM, WM, CSF) separately and reassembles the parts
- `--norm-gm-std-dev-scale 0.5` — scaling factor for the standard deviation of GM voxels in the hypernormalized FreeSurfer T1w image
- `--norm-csf-std-dev-scale 0.5` — scaling factor for the standard deviation of CSF voxels in the hypernormalized FreeSurfer T1w image
- `--norm-wm-std-dev-scale 0.5` — scaling factor for the standard deviation of WM voxels in the hypernormalized FreeSurfer T1w image
- `--single-pass-pial` — create pial surfaces in FreeSurfer with a single pass of mris_make_surfaces using hypernormalized T1w brain
- `--make-white-from-norm-t1` — use normalized T1w volume (if it exists) as input to FreeSurfer's mris_make_surfaces when making white surfaces
- `--multi-template-dir=` — directory for joint label fusion templates; each subfolder should contain a `T1w_brain.nii.gz` and a `Segmentation.nii.gz`
- `--t1-brain-mask=` — specify the path to the mask file to apply instead of the default during PreliminaryMasking and PreFreeSurfer stages

## Example command

```
module load singularity; singularity exec --cleanenv \
-B /scratch.global/tmadison/macaque_masks:/masks \
-B /projects/standard/faird/shared/code/internal/utilities/zlab_10p5T_nhp_processing/parcellations:/opt/dcan-tools/dcan_bold_proc/templates/parcellations \ 
-B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
-B /projects/standard/faird/shared/code/internal/utilities/zlab_10p5T_nhp_processing/MultiTemplates/MMU46011:/MultiTemplates \
-B /path/to/inputs/nhp_in:/bids_input:ro \
-B /path/to/outputs/nhp_out:/output \
/projects/standard/faird/shared/code/internal/pipelines/nhp-ABCD-BIDS/nhp-abcd-bids-pipeline-synth_0.2.11.sif /entrypoint.sh /bids_input /output \
--freesurfer-license=/opt/freesurfer/license.txt \
--ncpus 2 \
--multi-template-dir=/MultiTemplates \
--tl-reg-method ANTS_NO_INTERMEDIATE \
--hyper-normalization-method ROI_IPS \ 
--norm-gm-std-dev-scale 0.5 \
--norm-csf-std-dev-scale 0.5 \
--norm-wm-std-dev-scale 0.5 \
--single-pass-pial \
--participant-label {SUBJECT_ID} \
--t1-brain-mask=/masks/sub-{SUBJECT_ID}_ses-{SESSION_ID}_T1w_pre_mask_edit_dilM_ero.nii.gz \
--make-white-from-norm-t1 \
--bandstop 12 18
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
