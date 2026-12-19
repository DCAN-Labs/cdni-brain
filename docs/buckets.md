# Buckets

Buckets should generally be created and managed at the PI or group level.

For current Tier 2 allocations, bucket creation, naming requirements, and access procedures, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html) and [Reducing Tier 1 Footprint at MSI](https://userdocs.msi.umn.edu/storage/archiving_data.html).

MSI's current Tier 2 workflow includes creating a bucket with `s3cmd` and assigning collaborators through a bucket policy. Because this process may change, follow MSI's documentation rather than maintaining duplicate setup instructions here.

For s3cmd sync and get/put commands, see the [Data Transfer page](transfer.md#syncing-data-to-and-from-s3-buckets).

## Updating S3 Policy & Bucket Access

To gain access to an existing CDNI Tier 2 bucket, ask the bucket owner or another user who already has permission to manage its access. If you are unsure who currently has access, consult the Tier 2 tab of CDNI's data tracking spreadsheet.

MSI maintains the general process for creating bucket policies and granting collaborators access. See [Reducing Tier 1 Footprint at MSI](https://userdocs.msi.umn.edu/storage/archiving_data.html) for the current MSI-supported workflow.

Within CDNI, we commonly use the `set_s3policy` and `get_x500.sh` utilities described below to manage access to existing shared buckets. 

1. If you haven't already done so, add the line `export PATH="/projects/standard/faird/shared/code/internal/utilities/s3policy_bin/:$PATH"` to your `~/.bashrc`and open a new terminal after saving your changes in order for your changes to take effect.
   
2. Print list of current users with bucket access with the command<br> `/projects/standard/faird/shared/code/internal/utilities/MSI-utilities/s3_get_x500/get_x500.sh s3://bucket_name/`
   
3. Copy the *FULL LIST* (see **NOTE** below), append the x500 for the new user you wish to grant access (x500_3 in the example below), and feed into the `set_s3policy` command like so, excluding the s3:// prefix for the bucket name in the command:<br> `set_s3policy x500_1,x500_2,x500_3 bucket_name FULL`
   
4. Finally, update the list of users with access to the bucket in tier2 tab of CDNI's [tracking spreadsheet](https://docs.google.com/spreadsheets/d/1QpKYJQqhuxoQhErBscAEev9npsd1RgKS8KdCL6FiuEo/edit?usp=sharing)

**NOTE: You must copy the full list from `get_x500.sh` because every time you set a policy you need to list EVERYONE that needs access. You CANNOT just list that one person's x500: this will result in only that person having bucket access and access removal for all other x500s, including the bucket owner. `get_x500.sh` will also list your x500 since you need to have access to the bucket in order to run this command.**

If you do not have access to the `faird` share, you can create your own `get_x500.sh` script with the following code: 

```
# Give full path to bucket (ex: s3://bucket-name/)
bucket=$1

x500=$( for uid in $(s3cmd info ${bucket} | grep -oE '([0-9]{5})'); do s3info -u ${uid} | grep 'Sharing' | cut -d \@ -f 1 | cut -d \: -f 2; done )

all_x500s=$(echo $x500 | sed 's| |,|g')

echo $all_x500s

```

## Advanced S3 Policy Usage

For most CDNI workflows, `set_s3policy` should be sufficient. More advanced permissions can be configured through S3 bucket policies. Before manually modifying a Tier 2 bucket policy, review MSI's current bucket-access workflow in [Reducing Tier 1 Footprint at MSI](https://userdocs.msi.umn.edu/storage/archiving_data.html).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
