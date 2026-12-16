# NiBabies (infant-fMRIPrep)

- [NiBabies ReadTheDocs](https://nibabies.readthedocs.io/en/latest/)
- [NiBabies GitHub](https://github.com/nipreps/nibabies)

NiBabies is a robust pre-processing MRI and fMRI workflow that is part of the NiPreps family. NiBabies is designed and optimized for human infants between 0–2 years old. For in-depth usage information, see the [NiBabies usage page](https://nibabies.readthedocs.io/en/latest/usage.html).

## CDNI-recommended flags

| Flag | CDNI Default | Notes |
|------|-------------|-------|
| `--derivatives` | `/derivatives` | Pass precomputed BIBSnet segmentation |
| `--cifti-output` | `91k` | CDNI standard; 2mm grayordinate resolution |
| `--output-spaces` | `MNI152NLin6Asym:res-2` | CDNI standard template space |
| `--omp-nthreads` | `3` | Use `1` for deterministic outputs (see below) |
| `--age-months` | Participant's age | Planned deprecation — prefer a [BIDS sessions or participants file](https://nibabies.readthedocs.io/en/latest/usage.html#participant-ages) |
| `--norm-csf` | enabled | CDNI default for infant data |
| `--multi-step-reg` | enabled | CDNI default for infant data |

For deterministic outputs (identical results when rerun with same configuration), use `--omp-nthreads 1`, `--skull-strip-fixed-seed`, and `--random-seed <seed value>`.

If an error is encountered, check the [troubleshooting page](troubleshooting.md#nibabies-and-fmriprep).

## Example command

```
module load singularity

singularity='which singularity'

${singularity} run --cleanenv \
-B ${nibabies_in}/input/:/data:ro \
-B ${nibabies_out}/nibabies_outputs/:/out \
-B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
-B ${tmp_dir}/work_dir/:/work \
-B ${ext_derivs}/bibsnet_outputs/:/derivatives \
/projects/standard/faird/shared/code/external/pipelines/nibabies/nibabies_25.1.1.sif /data /out participant \
--participant-label {subject_ID} \ 
--age-months {age} \
--session-id {session_ID} \
--derivatives /derivatives \
--cifti-output 91k \
--omp-nthreads 3 \
--norm-csf \
--multi-step-reg \

-w /work
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
