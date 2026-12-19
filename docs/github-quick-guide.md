# GitHub at CDNI

For general GitHub concepts (repositories, branching, pull requests, issues), see [GitHub's own documentation](https://docs.github.com/en/get-started). This page covers CDNI-specific setup and conventions only.

## CDNI Setup Checklist

When you join the lab, complete the following:

1. **Create a GitHub account** at [github.com](https://github.com/) if you don't have one.
2. **Request access** to the [DCAN-Labs](https://github.com/DCAN-Labs) GitHub organization — ask your supervisor or the computing team.
3. **Set up SSH keys** on MSI and your local machine (see below).
4. **Explore key repos** — start with [cdni-brain](https://github.com/DCAN-Labs/cdni-brain) for documentation and ask your supervisor which project repos are relevant to your work.

## Setting Up SSH Keys

SSH keys are required to push code from MSI to GitHub. You'll need to do this separately for your **local machine** and for **MSI**.

```bash
# Generate a key (accept defaults, optionally set a passphrase)
ssh-keygen -t ed25519 -C "your_email@umn.edu"

# Copy the public key to your clipboard
cat ~/.ssh/id_ed25519.pub
```

Then add it to GitHub: **Settings → SSH and GPG keys → New SSH key**.

Test the connection:

```bash
ssh -T git@github.com
```

Repeat this process after logging into MSI so you have a separate key registered for MSI.

## Common Git Commands

For a full list of commands used within CDNI, see [Common Git Commands](git-commands.md).

Quick reference:

```bash
git status                        # see what's changed
git add <file>                    # stage a file
git commit -m "descriptive msg"   # commit staged changes
git push origin <branch>          # push to GitHub
git pull                          # pull latest changes
git checkout -b <branch-name>     # create and switch to a new branch
```

## Tips and Tricks

For more GitHub workflows used in the lab, see [Tips and Tricks](github-tips.md).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
