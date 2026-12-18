# Data Uploads and Transfer

Read: [Transferring Data To and From MSI](https://userdocs.msi.umn.edu/storage/transferring_data.html)

**DCAN Data Transfer Request**

If you require assistance or advice from the DCAN computing team on your data transfer (within and outside of MSI), please fill out the [data transfer request form](https://docs.google.com/forms/d/e/1FAIpQLSd84tpEaXS4C9afAneGUGnW6dUtMhS1J9zunWgn5VFQjgRhYA/viewform)

The data transfer method will depend on how much data you are transferring (number of files and size), where you are transferring the data to, and what the data are (consider data sharing restrictions).

1. If the data is being sent to a collaborator at another institution, make sure you know who the collaborator is and what method is being used to share the data. Some of DCAN Labs' more frequent collaborators include DEAP, INDI, and UPenn.

2. If you are trying to upload a small testing dataset (less than 10 subject-session pairs), you will most likely be uploading to Box. Box is a HIPAA compliant secure storage service that is available across many institutions. Make sure you have already clarified where the data is going on Box. Box is **not recommended** for large amounts of data. UMN has a [set of Box guides.](https://it.umn.edu/services-technologies/self-help-guides/box-secure-storage-work-files-folders)

3. Use services like s3 sync, rsync, and Globus to sync data / upload data to the appropriate, specified locations. 

For information on how to use MSI to transfer/track data, see [the Data Storage page.](storage.md)

## Transferring Data Between MSI and Local Storage

MSI supports several methods for transferring data between local computers and MSI storage.

For Tier 1, common options include SFTP and Globus. For larger or long-running transfers, Globus is generally preferred because it can manage retries and continue transfers without requiring an active browser session.

For current transfer methods and step-by-step instructions, see [Transferring Data To and From MSI](https://userdocs.msi.umn.edu/storage/transferring_data.html).

For Globus-specific setup and sharing guidance, see the [MSI Globus documentation](https://userdocs.msi.umn.edu/storage/globus.html).

## S3 Transfers

For current MSI guidance on Tier 2 storage and S3 access methods, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html) and [Tier 2 Data Management](https://userdocs.msi.umn.edu/storage/tier-2-data-management.html).

### Syncing Data to and from S3 Buckets

`s3cmd sync /path/to/file s3://bucket-name/` - sync a file to a bucket<br>
`s3cmd sync s3://bucket-name/file /path/to/folder/output/` - sync a file from a bucket<br>
`s3cmd sync s3://bucket-name/dir_name /destination/directory/path/ --recursive` - sync a folder from a bucket<br>
`s3cmd sync dir_name s3://bucket-name/  --recursive` - sync a folder to a bucket

- If you want to clear the prior contents of the directory that you are syncing to, include the `--delete-removed` flag to remove files that are present in the destination path but aren't present in the source path. *USE WITH CAUTION*
- If your job runs out of time before the data sync is complete, use `s3cmd sync --recursive --no-check-md5` to restart the sync process where it left off (even if the sync says complete)

*Or use `get`/`put`*:<br>
`s3cmd get s3://path/to/file /path/to/where/you/want/file/` - pull down single file<br>
`s3cmd put path/to/file s3://path/to/where/you/want/file/` - place a single file into bucket


!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
