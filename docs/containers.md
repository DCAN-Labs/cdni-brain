# Containers
Read:

* [Intro to Singularity and Docker Containers @ Cornell BioHPC](https://biohpc.cornell.edu/doc/singularity_v3.pdf)

* [Apptainer Quick Start Guide](https://apptainer.org/docs/user/main/quick_start.html)
DCAN Labs commonly uses Singularity/Apptainer containers on MSI to package software and dependencies for reproducible workflows.

For current MSI guidance on software modules and container-based software, see the [MSI Software Modules documentation](https://userdocs.msi.umn.edu/software/software_modules.html).

When using Singularity containers, options such as `--cleanenv` and `--no-home` may help reduce interference from the user's environment or home directory. Containers can also bind MSI files and directories into the container as needed by the workflow.

MSI supports running Singularity containers on compute resources. Docker images can be used as a source for Singularity images, while Docker itself is not run directly on standard MSI compute nodes.

Before running or building a Singularity image, request appropriate compute resources through Slurm and load the Singularity module:

```bash
module load singularity
```

`singularity pull name_of_singularity_image.sif docker://path_to_docker_image`


Note: `name_of_singularity_image.sif` can be anything. Generally, it is advisable to name it with the name of the codebase + the date. Also, `dcanumn` will typically be involved in `/path_to_docker_image`. To pull a specific tag of a docker_image, add `:tag` at the end of the `/path_to_docker_image`


Containers are typically run with a **singularity run** command, as demonstrated in various [sbatch script examples](pipelines.md) in this handbook.


**singularity shell** launches a shell within the container, which is often useful for debugging. Will allow you to interact with the folders inside the container. 


`singularity shell name_of_singularity_image.sif`

To leave the shell, run `exit`

For pulling Docker images, see [this document](https://docs.google.com/document/u/0/d/1w1g0kLSchPKvEI9pZIBmhavFd2Mq2-r82ozVaBuL9EI/edit).

*Note: make sure MIDB’s Virtual Machine is accessible for you before pulling Docker images. [See here to go through the process](vm.md).*

For building Docker containers and converting them to Singularity images, see the [Building Containers](container-builds.md) page.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
