#Welcome to the zelta wiki!

## FAQ


### Can I use zelta without installing?

You bet! `cd zelta` or into the downloaded repo directory and run your shell's equivalent of:

```sh
export PATH=`pwd`/bin:$PATH
export ZELTA_SHARE=`pwd`/share/zelta
```

Or add something like the above to your backup user's shell RC.


### How do I stop gawk from complaining about quotes and close commands?

This may be fixed in the `dev` branch, but many systems could benefit from:

`export AWK='awk'`


### How do I ensure I always get the most possible snapshots from both incremental and new backups?

Interactively, use `zelta sync -IR`. For the Zelta backup policy, use:

```yaml
REPLICATE: 1
INTERMEDIATE: 1
# Do not set DEPTH to check for new children
```