# XCP-D

- [XCP-D ReadTheDocs](https://xcp-d.readthedocs.io/en/stable/)
- [XCP-D GitHub](https://github.com/PennLINC/xcp_d)

XCP-D post-processes fMRIPrep, NiBabies, DCAN, and HCP outputs into denoised BOLD images, parcellated time series, and functional connectivity matrices. For general usage, see the [XCP-D usage page](https://xcp-d.readthedocs.io/en/latest/usage.html).

!!! warning "Do not use XCP-D smoothed outputs for analysis"
    XCP-D applies 6mm smoothing by default and outputs both smoothed and unsmoothed data. Use the **unsmoothed** outputs (`desc-denoised`) for all subsequent analyses.

## Mode selection

XCP-D ≥ 0.8.0 requires a `--mode` flag that sets sensible defaults. Use:

| Data type | Mode |
|---|---|
| Adults / children (fMRIPrep inputs) | `--mode abcd` |
| Infants (NiBabies inputs) | `--mode hbcd` |
| ABCD-BIDS outputs | `--mode abcd` with `--input-type dcan` |

For the full list of flags each mode sets, see the [XCP-D modes documentation](https://xcp-d.readthedocs.io/en/latest/usage.html).

## CDNI-recommended flags

Add these beyond the mode defaults:

- `--smoothing 0` — disable smoothing to avoid confusion about which outputs to use
- `--min-time 0` — set minimum good-frame seconds to 0 (default is 240 s / 4 min)
- `--lower-bpf 0.009` — match the DCANBOLDProc default bandpass lower cutoff
- `--motion-filter-type notch` with `--band-stop-min` and `--band-stop-max` — use notch filtering; calculate your dataset's respiratory artifact with [these tools](resp-rate.md) or use [estimated bandstop values](https://xcp-d.readthedocs.io/en/latest/workflows.html#motion-parameter-filtering-optional) based on age range
- `-r 35-45` — infant head radius for FD computation (NiBabies inputs only; adult default is 50)

If an error is encountered, check the [troubleshooting page](troubleshooting.md#xcp-d).

## Example command

!!! warning "XCP-D < 0.11.0 surface resampling bug"
    XCP-D < 0.11.0 has a bug where fsLR32k surface resampling doesn't use the MSMsulc sphere when available, causing mismatches with fMRIPrep >= 23.2.0 and < 25.1.3. Use fMRIPrep ≥ 25 with XCP-D ≥ 0.11.0.

Check this path for the most up to date version of XCP-D: `/projects/standard/faird/shared/code/external/pipelines/xcp_d`

```
module load singularity
singularity='which singularity'

${singularity} run --cleanenv \
-B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \ 
-B ${fmriprep_dir}/processed/fmriprep/sub-${subj_id}_ses-${ses_id}:/fmriprep_out \
-B ${xcpd_dir}/processed/sub-${subj_id}_ses-${ses_id}:/xcpd_out \
-B ${xcpd_dir}/work_dir/sub-${subj_id}_ses-${ses_id}:/wkdir \
/projects/standard/faird/shared/code/external/pipelines/xcp_d/xcp_d_0.12.0.sif \
--mode abcd \
--participant-label ${subj_id} \
--omp-nthreads 3 \ 
--smoothing 0 \
--min-time 0 \
--lower-bpf 0.009 \
--motion-filter-type notch \
--band-stop-min ${bandstopmin} \
--band-stop-max ${bandstopmax} \
-vv \
-w /wkdir \
/fmriprep_out /xcpd_out participant
```

Some common post-processing analysis scripts expect certain file formats that are different from the default XCP-D outputs. Because of this, it is recommended that you include these commands after your XCP-D command.

`/projects/standard/faird/shared/code/internal/utilities/xcpd2dcanmotion/run_xcpd2dcanmotion_on_func_dir.sh /path/to/sub/ses/func/`
- This script will convert the motion.hdf5 file to a .mat file, which is an expected input to template matching.
- There is another script in this directory to convert the motion.hdf5 file to a .tsv file — `convert_motion_hdf5_to_tsv.py` — which can be useful for other analyses.

`/projects/standard/faird/shared/code/internal/utilities/interpolate_timeseries_from_xcpd9 subID sesID task /path/to/sub/ses/func`
- This script will interpolate empty voxels from the midline (an artifact of the version of Freesurfer used in fMRIprep), which is an expected input to template matching.
- Do not include the `sub-` and `ses-` prefixes. The task input should be the condition of the data you're processing (e.g., rest, restNORDIC, MID, NBACK).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
