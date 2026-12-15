# Slurm Commands

Slurm is MSI's job scheduling and resource management system. Within CDNI, most data processing and analysis workflows that require compute resources are run through Slurm using batch jobs (`sbatch`) or interactive jobs (`srun`).

For current MSI guidance on writing job scripts, submitting jobs, monitoring jobs, and managing resources, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

Also see:

- [Slurm official site](https://slurm.schedmd.com/documentation.html)
- [Slurm commands cheat sheet](https://slurm.schedmd.com/pdfs/summary.pdf)

For interactive sessions using `srun`, see [Interactive Sessions](partitions.md#interactive-sessions).

For information about login nodes versus compute nodes, see our [Nodes and Partitions page](partitions.md).

## Job Parameters

Slurm job scripts use `#SBATCH` directives to specify the resources required by a job. Common resource requests include walltime, memory, CPUs, partitions, temporary storage, GPUs, output logs, and email notifications.

For current descriptions and examples of Slurm job parameters, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

For current partition names, walltime limits, memory limits, and available GPU resources, see the [MSI Shared Partitions documentation](https://userdocs.msi.umn.edu/compute/shared_partitions.html).

When creating CDNI jobs, it is especially important to:

- request only the resources your job is expected to need;
- choose an appropriate partition;
- verify the Slurm account being charged;
- verify any email address included in copied job scripts;
- write output and error logs to an appropriate project location.

For CDNI-specific resource optimization guidance, see the [Resource Optimization section](slurm-params.md#resource-optimization).

## Job Status

The commands below are commonly used within CDNI to monitor, inspect, cancel, and modify Slurm jobs.

For MSI's current job-monitoring and management guidance, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

### squeue

`squeue -al --me`: determine specifc jobs for your own account

`squeue -u username`: view all jobs submitted by a given user 

`squeue -A group_name`: check the queue for all groups one is under to determine which to submit under

`squeue -u <username> -h -t pending,running -r | wc -l`: count how many jobs you have in your queue, you can add more statuses if needed

OOD also has a [Jobs Dashboard](https://ondemand.msi.umn.edu/pun/sys/dashboard/activejobs) on their website to see the status of jobs that are running. 

### scancel

`scancel jobID_number`: cancel a submitted job

- Can also be used for job arrays by listing the job ID numbers as a comma separated list

### sacct

`sacct`: display accounting data for all jobs and job steps in the Slurm job accounting log or Slurm database

For general information about writing job scripts, requesting resources, submitting jobs, GPU jobs, job arrays, monitoring jobs, canceling jobs, and Fairshare, refer to the [MSI Slurm documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

For current MSI guidance on checking completed jobs and job history, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

## Modifying Submitted Jobs

`scontrol` can be used to inspect or modify certain properties of pending or running Slurm jobs.

```bash
# Show job details including time information
scontrol show JobId=<job_id>

# Change the account (useful when working across multiple PI groups)
scontrol update JobId=<job_id> Account=<group>

# Change the partition
scontrol update JobId=<job_id> Partition=<partition>
```

Some job properties can be modified with `scontrol`, but walltime changes may be restricted depending on the job state and MSI scheduling policy.

For current guidance on walltime and modifying jobs, see the [MSI Slurm Job Submission and Scheduling documentation](https://userdocs.msi.umn.edu/compute/slurm_job_submission.html).

## Releasing Held Jobs

If a job appears in the queue with the status `(launch failed requeued held)`, release it so it can re-enter the queue:

` scontrol release <job_id> `

To release multiple pending jobs for an account:

` for job in $(squeue -u <x500> -A <group> --state=PD --Format=JobID --noheader); do scontrol release $job; done `

## Job Submission Tips

1. After submitting jobs, check the first several jobs for immediate failures or unexpected behavior before allowing a large workflow to continue. Review Slurm output/error logs and job status as needed.

2. For large CDNI workflows that approach MSI's current scheduler limits, use the continuous submitter to submit jobs gradually. The CDNI continuous submitter is available at:

    ```text
    /projects/standard/faird/shared/code/internal/utilities/slurm_pipeline_wrappers/continuous_slurm_array_submitter
    ```

    Example submitter script:

    ```bash
    #!/bin/bash -l
    #SBATCH -J continuous_slurm_submitter
    #SBATCH --nodes=1
    #SBATCH --ntasks-per-node=3
    #SBATCH --cpus-per-task=1
    #SBATCH --mem=6gb
    #SBATCH -t 168:00:00
    #SBATCH --mail-type=ALL
    #SBATCH --mail-user=<YOURx500>@umn.edu
    #SBATCH -p max
    #SBATCH -o continuous_slurm_submitter_%A.out
    #SBATCH -e continuous_slurm_submitter_%A.err
    #SBATCH -A ACCOUNT

    source /home/umii/hendr522/SW/miniconda3/etc/profile.d/conda.sh

    python continuous_slurm_submitter.py --partition small,amdsmall --job-name abcd-hcp-pipeline_full --log-dir cont_slurm_submitter_logs --run_folder /path/to/project/folder/abcd-hcp-pipeline_scripts_with_s3_routines_with_ses/run_files.abcd-hcp-pipeline_full/ --n_cpus 8 --time_limit 48:00:00 --total_memory 20 --tmp_storage 100 --array-size 1000 --submission-interval 300 --account-name feczk001
    ```

3. Use the MSI account associated with the project or data being processed. See the [fairshare and priority section](optimizing.md#fairshare) for CDNI-specific context.

4. If a command or script writes output to a project owned by a different MSI group than your current group context, use `sg` to run the command under the correct group:

    ```bash
    sg faird -c "singularity run <...>"
    sg faird -c "sbatch sbatchscript.sh"
    ```

    More info: https://linux.die.net/man/1/sg

5. After starting a large submission, verify that jobs are not failing immediately. Common causes include permission problems, incorrect job configuration, invalid paths, and data issues. If jobs remain pending, check the reason reported by `squeue`.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
