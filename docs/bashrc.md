# Bashrc

To ensure that data and code created within CDNI projects can be appropriately shared with collaborators, configure your `.bashrc` as described below. This only needs to be completed once.

Open your `.bashrc` file with a text editor, e.g. `emacs ~/.bashrc` or `geany ~/.bashrc`.

Set umask to 002. The umask is the default permission applied to the files you create. Permissions are how self, groups (like `faird`) and other users can be given read, write, and execute access. With 002, self and group members can be given those permissions but no one else.

You will also need to add the path to the s3policy_bin, which you can read more about on [our S3 page](s3.md#granting-bucket-access).

Close the file and open a new terminal to apply the changes.

Here is a template for what your `.bashrc` should look like. You can add more as you use MSI more and determine what would be helpful. See [our Tips and Tricks page](roadblocks.md#bashrc-additions) for some potentially helpful `.bashrc` additions.

```bash
# .bashrc startup script for login shells
#

# Set your umask.
umask 002  

# Set the prompt.
PS1="\u@\h [\w] % "

# Add your aliases here.
# alias s='ssh -X'

# Set your environment variables here.
# export VISUAL=vim
export PATH="/projects/standard/faird/shared/code/internal/utilities/s3policy_bin/:$PATH"

# Uncomment the if statement below to enable bash completion.
# if [ -f /etc/bash_completion ]; then
#  source /etc/bash_completion
# fi

# Load modules here
# module load
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
