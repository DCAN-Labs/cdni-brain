# Connectome Workbench

[Connectome Workbench](https://humanconnectome.org/software/workbench-command) is an open source visualization and discovery tool used to view and manipulate neuroimaging data. To use on MSI, run `module load workbench`. Workbench is primarily used to work with CIFTIs and surface data (GIFTIs) and can also be used with volume data (NIfTIs).

!!! note "Older Workbench versions"
    Some CDNI tools may require older versions of Workbench. The MSI default is 2.0.1 (as of Summer 2025). If you are running into unexpected Workbench errors, try loading an older version (e.g. `1.4.2` or `1.5.0`).

There are two primary commands for workbench `wb_view` and `wb_command`.

- `wb_view` will open an interactive GUI used for inspecting images. This is often used during troubleshooting and QC.

- `wb_command` has a collection of commands used to print out file information, perform calculations, merge images, and other manipulations.

## Viewing Images

`wb_view path/to/image` will open the image in a GUI. This GUI can be super slow as it requires a lot of resources to run. For a chance to increase performance speed, grab an srun with more memory.

This GUI can be used to visually inspect many data types, including:

- CIFTI data (.dlabel, .dscalar, .dtseries, .pconn, etc)
- Surface data (.surf.gii files)
- Volume data (.nii/.nii.gz files)

Connectome Workbench has created some very useful tutorials on data visualization. They have a [Volume Viewing Tutorial](https://www.youtube.com/watch?v=TwMGQmltVrU) and a [Surface Viewing Tutorial](https://www.youtube.com/watch?v=bl_jCRHOoUI).

## Manipulating data

Here are some useful commands that are called with `wb_command <command> <options>`. To see the full usage of any command, run `wb_command <command>` with no inputs. Running `wb_command -list-commands` will show all of the possible workbench commands and a brief description of their function.

Here is a list of commonly used commands:

`-cifti-average`
- Create a row of average data from a CIFTI

`-cifti-correlation`
- Create dconn from dtseries

`-citfi-create-dense-scalar`
- Create dscalar from nifti

`-cifti-create-label`
- Create dlabel from gifti

`-cifti-math <expression> <output> -var <variable_name> <cifti_file>`
- Perform math expression on each matrix element of a CIFTI

`-cifti-reduce <input_cifti> <operation> <output_cifti>`
- Get certain stats from CIFTI rows/columns (i.e. max/min vals, sum/product, mean/stdev/median, etc)

`-cifti-parcellate`
- Turn dense CIFTI into a parcellated CIFTI

`-cifti-separate`
- Separates a CIFTI into separate GIFTIs/NIFTIs

`-cifti-smoothing`
- Create smoothed CIFTI with gaussian kernel

`-file-information <filepath>`
- List information about the contents of a file, like its dimensions and header information

`-metric-math <expression> <output> -var <variable_name> <cifti_file>`
- Perform math expression on each vertex of a GIFTI file

`-metric-reduce <input_gifti> <operation> <output_gifti>`
- Get certain stats from GIFTI rows/columns (i.e. max/min vals, sum/product, mean/stdev/median, etc)

`-metric-stats`
- Print stats from GIFTI columns (i.e. max/min vals, sum/product, mean/stdev/median, etc)

`-surface-information <filepath>`
- Get metadata from .surf.gii (i.e. vertices, triangles, bounding box, and spacing)

`-volume-label-import`
- Create label volume from volume file (assign names/colors to indices/indexes/ROIs of segmentation)

`-volume-to-surface-mapping <volume_file> <surface_file> <output_file>`
- Project volume data to surface

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
