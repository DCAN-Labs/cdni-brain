# Naxos

This option is best for single folder or file transfers to Tier 1 from CMRR servers (e.g. NAXOS or Concierge). 

## Connecting to the CMRR VPN

First you'll need to connect to the CMRR VPN via Cisco AnyConnect. 
    
1. On Cisco AnyConnect, select `UMN - Department Pools`
2. Select `AnyConnect-CMRR` as the Group
3. Enter your UMN x500 and password

## Finding Your Data

Then you'll need to log into the CMRR system and find the data you need.

1. From a browser you can navigate to this website: https://login2.cmrr.umn.edu/nxwebplayercan and follow this [CMRR login SOP.](https://www.cmrr.umn.edu/intranet/computer_help/connecting_macs_to_cmrr_servers_with_nx_-_use_instead/) Or you can connect via a local terminal by running `ssh CMRRusername@range1.cmrr.umn.edu`
2. Navigate to the server where the data was pushed to
    - NAXOS path: `/home/naxos2-raid2/dicom`
    - Concierge path: `/home/range5-raid26/MIDB`
3. Find your scan data. They are typically named with this format: `dateofscan-STXXX-PI-SUBID`
    - Date of scan format is year-month-day
    - Generally the PI's last name and the subject/session ID are included in the folder name

## Transferring to MSI

To transfer the data to MSI, you can run this command:

`scp -r /path/to/dicoms UMNx500@agate.msi.umn.edu:/path/to/dir/.`

- **NOTE:** Leave off the trailing slash from the dicom directory

- You can check the file count of the both directories to validate all of the expected data was transferred with the command `find /path/to/dicoms -type f | wc -l`

For general MSI guidance on transferring files into Tier 1 storage, including home and project space, see [Transferring Data To and From MSI](https://userdocs.msi.umn.edu/storage/transferring_data.html).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
