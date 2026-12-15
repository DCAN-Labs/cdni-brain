# MSI Tips and Tricks

This page will detail some tips for working on MSI, common roadblocks encountered on MSI, and how to fix them.

If you are experiencing errors/issues with general usage or Slurm, contact the MSI help desk (help@msi.umn.edu). If you're having issues that aren't detailed here, post a question in the `help-computing` channel on Slack.

For helpful `.bashrc` additions (functions, shortcuts, aliases), see the [.bashrc Additions](bashrc_additions.md) page.

## Disk Quota

If you get a `Disk quota exceeded` error:

* First check that the share isn't full: `groupquota -g share_name`

If the group isn't full, try changing the group of the file/directory:

* One file: `chgrp faird filename`

* All files in the current directory: `chgrp faird *`

* All files in a specific directory: `chgrp faird /projects/standard/faird/shared/*`

If the group is full:

* Check your usage for each share: `groupquota -u -g share_name`

* Check everyone usage for each share: `groupquota -a -g share_name`

* Post a message on slack alerting everyone that there is a quota issue. 

* If you know you have a large folder, consider moving data to the [s3](s3.md)

If you are running into space issues but can't tell where they are coming from:

   * Open a new terminal and type `ls -al` to see all hidden files in your home directory 

   * Do you see a lot of ".proc-" files? Run `rm -r .proc-*` to delete all files that start with that prefix

   * Run `cd .apptainer/cache/blob/blobs` and clear out the `sha256` and `oci-tmp` folders (run `rm -rf *` inside the folders to delete all of their contents without deleting the folder itself)

## Access

If you cannot access MSI or it's running slow:

* MSI will be down all day on the first Wednesday of each month

    * MSI can also run slow during the week of maintenance day

* Check the [status of MSI](https://status.msi.umn.edu/)

* Check the [status of MSI nodes](https://download.genomics.umn.edu/website/slurmnodes/index.html)

* Check if your home directory is full. MSI will remove the option to open an OpenOnDemand session if you've exceeded your 200GB quota

If someone can't read/write/change your folders/files:

* Run `chmod gu+rwx path/to/file/or/dir -R` (`-R` only needed for directories)

* This will open up read, write, and execute permissions for the file/directory for the group and user (yourself)

If you need to change your active group:

* Run `newgrp <share>`
    
* This will let you make new files in the proper group

* Read [more about the newgrp command](https://opensource.com/article/19/9/linux-chgrp-and-newgrp-commands#:~:text=The%20newgrp%20command%20allows%20a%20user%20to%20override,all%20files%20must%20have%20the%20same%20group%20ownership.)

If you are getting FileNotFound errors in paths using `/panfs/roc/`:

* MSI has moved the software library to a new location to migrate away from hardware that is being decommissioned

* These are the old paths and their new counterparts 

```
/soft	->  /common/software/install/migrated
/panfs/roc/msisoft	->  /common/software/install/migrated
/panfs/roc/soft/el6 ->  /common/software/install/migrated.softel6
/panfs/roc/intel	->  /common/software/install/migrated.intel
```

* Find out more information about how to [update paths after a library migration](https://www.msi.umn.edu/support/faq/how-do-i-update-my-workflow-after-software-library-migration)

## Application Errors

If you get this error when trying to use Firefox:
            
    "Firefox is already running, but is not responding. To use Firefox, you must first close the existing Firefox process, restart your device, or use a different profile."

There are two possible causes:

1. Another Firefox process is already running under your MSI profile (possibly in a separate session) in which case you must close that Firefox instance before launching a new one.

2. A previous Firefox process terminated abnormally (e.g. due to MSI session timing out while Firefox was running), leaving Firefox profile lock files in your ~/.mozilla directory which prevent Firefox from launching.   

There are two options to fix this:

* Run `firefox -P` and select default 

* Run this command to delete the lock files: 
    ```files=`find ~/.mozilla -name "*lock"`; for file in `echo $files`; do echo "removing $file..."; rm "$file"; done```

* If issue persists, try open the file with `chromium-browser html_file_to_open` 

If chromium fails to launch with a profile lock error (or fails to launch with no error message):

* Run this command to remove the lock files: `rm -rf ~/.config/chromium/Singleton*` 


!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).