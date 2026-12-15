# ANTS

[ANTS](https://github.com/ANTsX/ANTs) is a neuroimaging software that is primarily used with processing pipelines for anatomical pre-processing (denoising, bias field correction, registration, etc). Sometimes you will need to do these steps outside of the processing pipeline.

Here are some common commands:

`atropos`
- Segmentation tool that can be used for brainmasking (primarily used in infants)

`denoiseImage`
- Denoise an anatomical image

`N4BiasFieldCorrection`
- Apply bias field correction to fix signal inhomogenaity in anatomical images

`antsApplyTransform`
- Apply ANTs transform

`antsRegistration`
- High-quality brain registration algorithm

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
