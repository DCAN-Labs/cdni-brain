# s5cmd

When working with large Tier 2 buckets, CDNI users may use the `s5cmd` client for operations such as `du` and `ls`. This is a CDNI-specific workflow that uses the shared installation available through the `faird` project space.

For general MSI Tier 2 access methods, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).

The usage is similar to s3cmd except that it requires the `--endpoint-url` argument to specify MSI's S3 (Tier 2) instead of the default (AWS S3). For example: `s5cmd --endpoint-url https://s3.msi.umn.edu du -H s3://MY_BUCKET/*`

## Setup

Add the following to your `.bashrc` — (1) the path where s5cmd is installed on MSI, (2) the code for path completion, and (3) your S3 credentials (see [S3 Credentials](s3.md#s3-credentials)):

```bash
# path to s5cmd installed on MSI
export PATH=$PATH:/projects/standard/faird/shared/code/external/utilities/s5cmd
# prepare autocompletion suggestions for s5cmd and save them to COMPREPLY array
_s5cmd_cli_bash_autocomplete() {
	if [[ "${COMP_WORDS[0]}" != "source" ]]; then
		COMPREPLY=()
		local opts cur cmd
		cur="${COMP_WORDS[COMP_CWORD]}"
		cmd="${COMP_LINE:0:$COMP_POINT}"
		[ "${COMP_LINE:COMP_POINT-1:$COMP_POINT}" == " " ] \
			&& cmd="${cmd} ''" 
		opts=$($cmd --generate-bash-completion)
		while IFS='' read -r line;
		do
			COMPREPLY+=("$line");
		done \
		< <(compgen -o bashdefault -o default -o nospace -W "${opts}" -- "${cur}")
		return 0
	fi
}
# call the _s5cmd_cli_bash_autocomplete to complete s5cmd command. 
complete -o nospace -F _s5cmd_cli_bash_autocomplete s5cmd

# export S3 credentials from s3info
export AWS_SECRET_ACCESS_KEY=$(s3info | grep Secret | awk '{ print $NF }' )
export AWS_ACCESS_KEY_ID=$(s3info | grep Access | awk '{ print $NF }' )
```

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
