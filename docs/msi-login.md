# Getting Connected

The pages here focus on CDNI-specific practices only. Refer to MSI's official [MSI User Documentation](https://userdocs.msi.umn.edu/) for more detailed general information. 

## Duo 2-Factor Authentication

You must set up Duo 2 Factor Authentication in order to access any internal UMN resource like MSI. 

Instructions: [Duo Guide](https://it.umn.edu/services-technologies/self-help-guides/duo-set-use-duo-security) 

## UMN VPN

On campus: No VPN needed for MSI access when connected to `eduroam` WIFI network. 

Off campus: VPN required. Typically, we use Split Tunnel. A CMRR-specific VPN is required for access to CMRR servers. 

For UMN VPN installation and connection instructions, see the [UMN VPN guide](https://it.umn.edu/services-technologies/virtual-private-network-vpn).

## Connecting to MSI

**MSI Access**

Visit  [Eligibility & Access Instructions](https://www.msi.umn.edu/content/eligibility-getting-access) for more detailed guidelines on eligibility and access requirements. 

To gain access to `faird`, ask Kim or Luci to add you to that share. This is the default share that most new people or outside collaborators are added to. This is where most of the commonly used scripts/pipelines are stored so it is important to have access to this share if you will be working with CDNI softwares.

If you are looking for access to an s3 bucket, you will need to have logged into MSI at least once. 

**Remote Desktop**

[Open OnDemand Dashboard](https://ondemand.msi.umn.edu/pun/sys/dashboard)

MSI's Open OnDemand service provides browser-based access to interactive desktops, files, terminal sessions, jobs, and applications running on MSI resources. See the [MSI Open OnDemand documentation](https://userdocs.msi.umn.edu/compute/open-ondemand-support.html).

For information about interactive compute sessions and when to use Open OnDemand versus the command line, see [Interactive HPC](https://userdocs.msi.umn.edu/compute/interactive_compute.html).

**Local Terminal**

MSI can also be accessed through SSH from a terminal on your local computer. 

Follow the [MSI SSH Keys guide](https://userdocs.msi.umn.edu/connect/ssh_keys.html) to configure SSH access.

**VS Code**

MSI supports connecting to compute resources through Visual Studio Code using SSH. See [MSI's Connecting to Compute documentation](https://userdocs.msi.umn.edu/connect/connect_compute.html#connect-from-visual-studio-code-vscode) for more.

For CDNI-specific VS Code configuration and workflows, see our [VS Code page](vscode.md).

## Permissions and Share Access

To ensure that data and code created within CDNI projects can be appropriately shared with collaborators, configure your `.bashrc` as described on the [Bashrc page](bashrc.md). This only needs to be completed once.

For general information about MSI project and shared storage locations, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).


For questions, suggestions, or to note any errors, [post a Github issue](https://github.com/kweldon1/cdni-brain/issues).
