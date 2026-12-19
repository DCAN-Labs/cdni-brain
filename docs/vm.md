# Virtual Machine (Container Building)

DCAN Labs has access to a Virtual Machine (VM) for the purpose of building Docker application containers (Docker builds require root access, which is not permitted to general users on the main MSI clusters, thus the need for the VM). The process to sign up for access to MIDB's VM for use with container developing is as follows:

## How to Get VM Access

1. Reach out to Kim or Luci and indicate that you would like access to the container, what project(s) it is needed for, and why. 
2. Read the below *How to Use the VM* section Audrey put together on how to properly use the VM.
3. After you get approval to request access from Luci or Kim, request access from OIT by submitting a ticket to help@umn.edu. Here is a template for the email:

            Subject Line: Add me to VM: umii-midbig-dev-docker.oit.umn.edu
            Body: 
            Hello, 
            Can you please add me to the VM: umii-midbig-dev-docker.oit.umn.edu? My x500 is <x500>. 
            As is the case with all other users please give me SUDO privileges to the VM.

4. After you receive access, try the following test to ensure that your access is working
    * Run `ssh <x500>@umii-midbig-dev-docker.oit.umn.edu`
    * When prompted enter your UMN ID password and two-factor authenticate with DUO
    * If that all works try testing if you have "sudo" privileges by typing `sudo docker images`
    * If you get an output that looks like the attached picture, you are all set, if not let Kim or Luci know.

    ![vm_example](img/vm_example.png)

5. For troubleshooting issues, there is a tiered triage system
    * Kim and Luci will handle minor troubleshooting and access
    * If issues continue to occur, Kim or Luci will reach out to Tim 

## How to Use the VM

Once you have access, log into an Agate node and SSH into the VM:

- Run `ssh -Y <x500>@umii-midbig-dev-docker.oit.umn.edu`

Before building, check that there is room:

- Run `sudo docker images` to check for images already made — there should only be 2 built at once
- Run `sudo du -sh /home/*` and `sudo du -sh /tmp/*` to check space per user — there is 128 GB of shared space

For the full container build workflow (building, pushing, converting to Singularity, and troubleshooting), see the [Building Containers](container-builds.md) page.


!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).