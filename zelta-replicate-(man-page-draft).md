## NAME

zelta replicate, zelta backup, zelta sync - Efficiently replicate a ZFS dataset.
zelta clone - Clone a dataset tree.

## SYNOPSIS

`zelta sync` [-jqvcnpRSsTtIiMu] [-d#] [-L#] [user@][host:]source/dataset [initiator.host] [user@][host:]target/dataset


## DESCRIPTION

**zelta replicate** attempts to intelligently replicate snapshots between ZFS datasets, optimizing for complete backups of all snapshots by default. It's flexible enough to support many backup and failover scenarios, and supports various options to control changes to the replication process, output format, and behavior.

`zelta replicate` works locally and as a "pull" or "push" backup to other systems via SSH by specifying an endpoint in the *[user@][host:]dataset/name* format.

Unlike manually working with `zfs send | zfs receive`, `zelta sync` will walk though child snapshots to ensure they are synced efficiently as well, even if snapshots are not consistent between the source and target. This is important for ensuring safe replication for dataset trees with varying snapshot policies.

The default send/receive default flags can be changed in `zelta.env`:
```sh
ZELTA_SEND_FLAGS="-Lcp"
ZELTA_RECEIVE_FLAGS="-ux mountpoint"
ZELTA_INTR_FLAGS="-i"
ZELTA_DEPTH=""
```

See the `zelta.env` example file for more detail.

## OPTIONS

**-i:** This is the default mode for `zelta sync`. Using the `zfs send -i` option, only replicate the latest stream from the source to the target.

**-I** This is the default mode for `zelta replicate` and `zelta backup`. Replicate intermediate incremental streams from the source and target's matching dataset to the newest. This option is ignored if the target doesn't exist, so be sure to include **-R** if you intend to retain snapshot history for new replications.

**-n** Run with dry run mode. Don't replicate, but show `zfs` commands that would be run and report expected transfer sizes.

**-j** Produce JSON output for the replication job, suppressing all other output. Stream names and error messages will be included in lists inside the JSON block. Incremental streams will be listed in the format: *@earliest-snapshot::dataset@latest-snapshot*

**-p** Attempt to use a progress viewer. `pv` will be used by default, otherwise `dd status=progress` will be used.

**-q** Suppress most output and display only errors.

**-R** Passes `-R` to the `zfs send` commands. If the target doesn't exist, all earlier streams and children will be replicated. If the target does exist, use `zfs send`'s recursive replication stream. If source snapshots are always made recursively and consistently, 
using **-Rd1** for incremental streams will be more efficient because it will limit `zfs list` operations.

**-z** "Zelta pipe" simple output, useful in conjunction with other command line tools like `zelta backup`. Displays errors and then a status message of four numbers separated by spaces:

        #received bytes time error_code

**-v** Enable verbose output for detailed information during operation. Use an addition `-v` to print all standard error and standard output.

**-d #** Limits the depth of the `zfs list` operation, thereby changing the replication depth as well. Note that if using **zelta sync -R**, -R will also be passed to `zfs send` which will attempt to replicate children.


## EXAMPLES

The examples below can be used to both create a new target dataset and to update the target with new data from the source.

**Local synchronization:** Synchronize a dataset and all of its snapshots from a local source dataset to a local target dataset, creating a snapshot only if necessary to get the latest data.

```sh
zelta backup tank/source_dataset tank/target_dataset
```

**Migrate remote data to localhost:** Create a snapshot and replicate it from a remote source to a local target, only if the source has new written data.

```sh
zelta sync -ss remote_host:tank/source_dataset tank/target_dataset
```

**Update with minimal `zfs list` commands** Replicate a local dataset tree to a remote target while assuming that snapshots are always created recursively; this will minimizing the number of required `zfs list` and `ssh` commands.

```sh
zelta replicate -Rd1 remote_host:tank/source_dataset tank/target_dataset
```