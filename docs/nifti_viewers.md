# NIfTI Viewers

## FSLeyes

FSLeyes is the FSL tool to visualize data. FSL is primarily for use with volume data (.nii / .nii.gz) and is commonly used to view brain segmentations, since they have a better color palette to choose from compared to Workbench. FSLeyes is also generally quicker to use than wb_view. To use on MSI, run `module load fsl` and open with `fsleyes <image>`.

FSL also has its own collection of commands used to manipulate neuroimaging data. It can perform a variety of operations on images, including arithmetic functions, printing out file information, and manipulating the size of an image. Below are some commonly used commands.

`cluster`
- Detects contiguous chunks of voxels, used for cleaning brainmasks

`flirt` and `fnirt`
- Linear and non-linear image registration

`fsledithd`
- Edit nifti file header

`fslhd` and `fslinfo`
- Print header information. fslhd is more verbose

`fslmaths`
- Arithmetic manipulations, apply brainmask, subtract an image from another, binarize, make masks, realigning, etc

`fslmerge`
- Concat images across space/time

`fslroi`
- Extract part of image across space/time

`fslstats`
- Get/compute image statistics

`mcflirt`
- Motion correction of BOLD data

## AFNI

[AFNI](https://afni.nimh.nih.gov/) is a toolbox of multiple programming languages that can perform many of the same data manipulations as FSL. To use on MSI, run `module load afni` and open the GUI with `afni`.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
