# High-Performance Computing (HPC) Resources 

[Read: HPC @ MSI](https://www.msi.umn.edu/content/interactive-hpc)

MSI provides high-performance computing resources for storing and accessing research data, running computational workflows, and performing other resource-intensive tasks.

For an overview of MSI's current computing resources and documentation, see the [MSI User Documentation](https://userdocs.msi.umn.edu/).

!!! warning "Monthly Maintenance"
    MSI typically undergoes scheduled maintenance on the first Wednesday of each month. Jobs may remain pending if their requested runtime would overlap the upcoming maintenance period. Check the [MSI status page](https://status.msi.umn.edu/) for current maintenance notices and service updates.


## Open OnDemand

Open OnDemand is MSI's browser-based interface for accessing compute resources, files, terminal sessions, interactive desktops, and supported applications.

For current instructions on launching desktops and other interactive applications, see the [MSI Open OnDemand documentation](https://userdocs.msi.umn.edu/compute/open-ondemand-support.html).

You can access Open OnDemand directly at [ondemand.msi.umn.edu](https://ondemand.msi.umn.edu/).
    
![Open OnDemand Window](img/ood_example.png)

## Secure Shell (SSH)

MSI can also be accessed from a local terminal using SSH. SSH can be used to access MSI login nodes, navigate files, submit jobs, and begin interactive computing sessions.

For current SSH setup and connection instructions, see the [MSI SSH Keys documentation](https://userdocs.msi.umn.edu/connect/ssh_keys.html) and [Connecting to Compute](https://userdocs.msi.umn.edu/connect/connect_compute.html).

## srun

`srun` can be used to request an interactive compute session from an MSI login node or Open OnDemand terminal. Interactive sessions should be used for computational work that should not be performed directly on a login node.

For current `srun` syntax and interactive computing guidance, see the [MSI Interactive HPC documentation](https://userdocs.msi.umn.edu/compute/interactive_compute.html).

For CDNI-specific Slurm examples and recommendations, see our [SLURM Jobs page](slurm-params.md).

## SBATCH

`sbatch` is used to submit non-interactive batch jobs to MSI's Slurm scheduler. Batch scripts specify the resources required by a job and the commands that should be executed.

For current MSI guidance on writing, submitting, monitoring, and canceling Slurm jobs, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

For CDNI-specific examples and recommendations, see our [Slurm Jobs page](slurm-params.md).

## Jupyter Notebooks

Jupyter provides browser-based notebook environments for interactive data analysis, visualization, and exploratory scripting. Jupyter environments can be launched through MSI's Open OnDemand interface.

* Jupyter notebooks can be useful for initial data exploration and testing.
* For production or formalized workflows, scripts and version-controlled code are generally preferred.

For information about accessing interactive applications through Open OnDemand, see the [MSI Open OnDemand documentation](https://userdocs.msi.umn.edu/compute/open-ondemand-support.html).

For CDNI-specific Tier 1 storage guidance, project groups, directory structure, and scratch space, see the [Tier 1 Storage](storage.md) page.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
