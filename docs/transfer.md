# Data Uploads and Transfer

Read: [Transferring Data To and From MSI](https://userdocs.msi.umn.edu/storage/transferring_data.html)

## Transferring Data Between MSI and Local Storage

MSI supports several methods for transferring data between local computers and MSI storage.

For Tier 1, common options include SFTP and Globus. For larger or long-running transfers, Globus is generally preferred because it can manage retries and continue transfers without requiring an active browser session.

For small transfers or sharing data with external collaborators, [Box](https://it.umn.edu/services-technologies/self-help-guides/box-secure-storage-work-files-folders) is a HIPAA-compliant option available across many institutions. Box is not recommended for large datasets.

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
