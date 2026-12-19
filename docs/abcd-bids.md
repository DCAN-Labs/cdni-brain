# ABCD-BIDS (abcd-hcp-pipeline)

!!! warning "Use ABCD-BIDS for legacy data only"
    ABCD-BIDS should only be used when comparing against legacy data processed with that pipeline (e.g., ABCD, HCP). All newly collected datasets should be processed with fMRIPrep and XCP-D.

- [abcd-hcp-pipeline ReadTheDocs](https://abcd-hcp-pipeline.readthedocs.io/en/latest/)
- [abcd-hcp-pipeline GitHub](https://github.com/DCAN-Labs/abcd-hcp-pipeline)

This pipeline provides an interface for processing BIDS-formatted MRI datasets using the DCAN-HCP pipeline and supporting modules including DCANBOLDProcessing and DCAN Executive Summary. For additional usage, see the [usage documentation](https://abcd-hcp-pipeline.readthedocs.io/en/latest/usage/).

## Preferred flags

- `--freesurfer-license` — if using Docker or Singularity, you will need to acquire and provide your own FreeSurfer license. The license can be acquired by filling out [this form](https://surfer.nmr.mgh.harvard.edu/registration.html).
- `--participant-label` — optional list of participant IDs to run. Default is all IDs found under the BIDS input directory. The participant label does not include the `sub-` prefix.
- `--stages` — specify a subset of stages to run. Can be used to rerun some or all of the pipeline after completing it once, or resume an incomplete runthrough. Valid stage names: `PreFreeSurfer`, `FreeSurfer`, `PostFreeSurfer`, `FMRIVolume`, `FMRISurface`, `DCANBOLDProcessing`, `ExecutiveSummary`, `CustomClean`.
- `--ncpus` — number of cores to use for concurrent processing and algorithmic speedups. Warning: causes ANTs and FreeSurfer to produce non-deterministic results.
- `--custom-clean` — runs DCAN cleaning script after the pipeline completes successfully to delete pipeline outputs based on the file structure specified in the custom-clean JSON.
- `--bandstop` — parameters for motion regressor band-stop filter. Recommended for data acquired at >1 Hz (TR < 1 second). See [suggested filter ranges](https://xcp-d.readthedocs.io/en/latest/generalworkflow.html#id3).

If an error is encountered, check the [troubleshooting page](troubleshooting.md#abcd-bids).

## Example command

```
module load singularity
singularity='which singularity'

${singularity} run --cleanenv --no-home \
-B /projects/standard/faird/shared/code/external/utilities/freesurfer_license/license.txt:/opt/freesurfer/license.txt \
-B ${BIDS_path}/input_data:/data:ro \
-B ${out_path}/outputs:/out \
/projects/standard/faird/shared/code/internal/pipelines/ABCD-BIDS/abcd-hcp-pipeline_latest.sif /data/out \
--freesurfer-license=/opt/freesurfer/license.txt \
--participant-label subject_ID \
--stages "PreFreeSurfer:ExecutiveSummary" \
--ncpus 8
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
