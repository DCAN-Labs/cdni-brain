# Nodes and Partitions

## Nodes

MSI uses login nodes as the entry point for accessing compute resources, navigating files, transferring data, and interacting with the Slurm scheduler. Computationally intensive work should be performed on compute nodes rather than directly on login nodes.

For current information about login nodes, compute nodes, usage limits, and appropriate tasks for each, see the [MSI Compute Need to Know documentation](https://userdocs.msi.umn.edu/compute/cluster_info.html).

For CDNI-specific guidance on submitting `sbatch` jobs and requesting interactive `srun` sessions, see our [Slurm Jobs page](slurm-params.md).

## Partitions

MSI uses Slurm partitions to organize jobs based on resource requirements such as CPU cores, memory, walltime, GPU availability, and node count. Different partitions have different hardware and resource limits.

For the current list of shared partitions, resource limits, and guidance on choosing the appropriate partition, see the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

MSI's current primary HPC system is Agate. Check the [MSI Status page](https://status.msi.umn.edu/) for current system availability and maintenance notices.

Note: Now that MSI has retired the old Mesabi cluster and collapsed the Mangi nodes onto the Agate cluster, all partitions should be available to you when requesting resources.

When submitting jobs to Slurm, it is important to choose a partition that matches the resources required by your job. [Our resource optimization section](slurm-params.md#resource-optimization) provides CDNI-specific guidance for estimating appropriate resource requests.

For general MSI guidance on choosing partitions and right-sizing jobs, see the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

## Partition Resources

Each MSI partition has its own resource limits, including available CPU cores, memory, walltime, GPUs, local scratch space, and maximum node counts. These limits may change as MSI hardware and scheduling policies are updated.

For the current partition names, hardware specifications, resource limits, and available GPU types, see the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

Common Slurm resource options include:

- `--partition` or `-p` to select a partition
- `--time` to request walltime
- `--mem` to request memory
- `--mem-per-cpu` to request memory per CPU
- `--nodes` to request a number of nodes
- `--ntasks` to request tasks or CPU resources
- `--tmp` to request local temporary storage
- `--gres` to request GPUs or other generic resources

For current Slurm job-script examples and submission guidance, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

For full definitions of each partition resource column (cores per node, memory, walltime, local scratch, GPU types, node sharing), see the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

For CDNI-specific guidance on choosing resource values, see [Resource Optimization](slurm-params.md#resource-optimization).

## Interactive Sessions

Interactive sessions allow you to work directly on a compute node in real time. This is useful for testing commands, debugging scripts, or running short tasks that need more resources than the login node allows.

Use `srun` to request an interactive session:

```bash
srun -N 1 --ntasks-per-node=4 --mem=16gb -t 2:00:00 -p interactive --pty bash
```

Adjust `--ntasks-per-node`, `--mem`, and `-t` to match your needs. Use the `interactive` partition for short sessions; for longer or heavier work, choose an appropriate partition from the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

For full guidance on interactive compute, see the [MSI Interactive HPC documentation](https://userdocs.msi.umn.edu/compute/interactive_compute.html).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
