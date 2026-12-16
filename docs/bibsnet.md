# BIBSnet

- [BIBSnet ReadTheDocs](https://bibsnet.readthedocs.io)
- [BIBSnet GitHub](https://github.com/DCAN-Labs/BIBSnet)

BIBSnet is a segmentation pipeline including stages `prebibsnet`, `bibsnet`, and `postbibsnet`.

!!! warning
    Do not run BIBSnet outside of the container.

## Example command

```
/usr/bin/singularity run --nv \
-B /path/to/input/:/input \
-B /path/to/output/:/output \
-B /path/to/working/directory/:/work \
/projects/standard/faird/shared/code/internal/pipelines/bibsnet_container/bibsnet_v3.0.0.sif \
/input /output participant -start prebibsnet -end postbibsnet -v \
--participant-label ${subject_id} \
-w /work
```

For troubleshooting information, see the [Testing BIBSnet page](bibsnet-testing.md).

!!! question "Questions or feedback?"
    For questions, suggestions, or errors, [post a GitHub issue](https://github.com/kweldon1/cdni-brain/issues).
