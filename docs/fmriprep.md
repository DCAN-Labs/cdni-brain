# fMRIPrep

- [fMRIPrep ReadTheDocs](https://fmriprep.org/en/stable/)
- [fMRIPrep GitHub](https://github.com/nipreps/fmriprep)

For general usage, see the [fMRIPrep usage page](https://fmriprep.org/en/stable/usage.html).

## CDNI-recommended flags

- `--cifti-output 91k` — CDNI standard output resolution
- `--output-spaces MNI152NLin6Asym:res-2` — CDNI standard volume template space
- `--nprocs 32` — set to match the number of CPUs in your sbatch job
- `--omp-nthreads 3` — CDNI default; use `1` for deterministic outputs (also add `--skull-strip-fixed-seed` and `--random-seed <value>`)
- `--project-goodvoxels` — prevent high-variance voxels from being projected to the surface
- `-vv` — verbose logging, useful for troubleshooting

If an error is encountered, check the [troubleshooting page](troubleshooting.md#nibabies-and-fmriprep).

!!! warning "fMRIPrep < 25.2.4 distortion correction bug"
    Versions of fMRIPrep < 25.2.4 run with `--subject-anatomical-reference sessionwise` have a bug where distortion correction will not be applied to each session.

## Example command

```
module load singularity

singularity='which singularity'

${singularity} run --cleanenv \
-B ${fmriprep_in}/input:/data:ro \
-B ${fmriprep_out}/bcp_fmriprep_outputs:/out \
-B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
-B /tmp:/work \
/projects/standard/faird/shared/code/external/pipelines/fmriprep/fmriprep_25.2.4.sif /data/out participant \
--participant-label {subject_ID} \
--cifti-output 91k \
--omp-nthreads 3 \
--clean-workdir \
--project-goodvoxels \
-vv \
-w /work
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
