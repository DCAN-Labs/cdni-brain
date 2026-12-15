# MSI Module System (Loading Software Packages)

MSI uses the Environment Modules "module" system for providing access to various software packages. See more information here: [Software Modules](https://userdocs.msi.umn.edu/software/software_modules.html). 

For a list of documented software available on MSI systems, see the [MSI Available Software documentation](https://userdocs.msi.umn.edu/software/package_docs/index.html). MSI hosts additional software modules not in this list; use `module avail` to check for them. 

## Commonly Used Modules in CDNI
* fsl 
* workbench
    * Some CDNI workflows may require a specific Workbench version for compatibility. Use `module avail workbench` to see the versions currently available on MSI, and load the version required by your workflow.
* freesurfer
* matlab
    * Use `module avail matlab` to see the versions currently available on MSI.
* tree
    - Allows you to print a directory structure tree
* libreoffice
    - Helpful for viewing csv files (similar to excel). Note that you must provide the full path to the file you wish to view, a relative path won't work
* vscode
    - Allows you to use VS Code on MSI
* cubids
    - Alternative option instead of loading the cubids miniconda environment
* dcmtk
    - Provides `dcmdump` for viewing DICOM file metadata (useful during BIDS conversion)
* singularity
    - For building/accessing singularity (/ Apptainer) images
* textadept
    - Simple text editor
* itksnap
    - DICOM viewer and editor

## Removing Modules and Resolving Conflicts

Modules modify the user’s PATH variable while loaded, which can occasionally conflict with other modules and tools. This is why it is recommened to not load too many modules by default in your `.bashrc`. Unloading a module can be done with `module rm <module name>`. Unloading reverts the PATH variable, which should resolve conflicts. Note that loading certain modules triggers the loading of additional modules as dependencies; e.g. `module load freesurfer` also loads `matlab` and `netcdf`. In these cases, unloading the first module `module rm freesurfer` does **not** unload those additional modules. 

Conda environments and user profile installs can also cause conflicts with the module system on MSI. If running `module load <module name>` doesn't successfully load the specified module, this potentially means that module is already being called from another spot. Use `which <module name>` to see where it is coming from. However, this won't always work for determining the version. 

Possible ways to resolving these conflicts include deactivating your current conda environment or clearing out your local user installs (if that is the specified path where from which your module is loaded). However, deactivating your current conda environment may not make sense if you need other installs within that environment for your use case.  


## Requesting a Module from MSI

To request the inclusion of a new module within MSI's infrastructure, email help@msi.umn.edu with a module request. You may use the provided email structure below as a template:

```
Subject: Module Support Request: [Module Name] for [Description]

Hi,

I am reaching out to request support for the module [Module Name] to be integrated into MSI's
infrastructure for [brief description of module purpose on MSI].

The PI groups faird, feczk001, miran045, smnelson, btervocl, bart, and rando149 would
be actively using this module. [Include any other relevant information such as examples
of the work, study, or project it is going to be used for.]

Link to module: [Insert Module Link]

Thanks,
[Your Name]
```

Be prepared for possible clarifications or questions from MSI. Respond promptly and provide any necessary additional information.

Once approved, let CDNI know in #help-computing!


!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
