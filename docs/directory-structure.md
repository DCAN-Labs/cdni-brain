# Directory Structure

Within CDNI, project shares generally follow a directory structure similar to the example below. This organization contains CDNI-specific conventions within MSI's standard project space:

```
|--projects
    |--standard
       |--<group>
          |--shared
             |--code
                |--external
                    |--pipelines
                    |--utilities
                    |--analysis
                    |--envs
                |--internal
                    |--same subdirs as external
             |--projects
             |--data
          |--<old_home_dirs>
```

For MSI's general project-space and shared-directory structure, see the [MSI File Storage documentation](https://userdocs.msi.umn.edu/storage/storage.html).

- If you are working on something that other CDNI members may need to access, use the appropriate shared project location rather than your private home directory.
- MSI home directories are intended for personal configuration, source code, and smaller working files. Shared research data should generally be stored in the appropriate project space.

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
