## NAME

zelta sync, zsync, zpull - Efficiently replicate a ZFS volume.


## SYNOPSIS

`zelta sync` [-iInjqRzv] [-d#] [user@][host:]source/dataset [user@][host:]target/dataset


## DESCRIPTION

**zelta sync** attempts to intelligently replicate snapshots between ZFS datasets, optimizing for fast recursive migrations by default. It's flexible enough to support many backup and failover scenarios, and supports various options to control changes to the replication process, output format, and behavior.

`zelta sync` works locally and as a "pull" or "push" backup to other systems via SSH by specifying an endpoint in the *[user@][host:]dataset/name* format.

Unlike manually working with `zfs send | zfs receive`, `zelta sync` will walk though child snapshots to ensure they are synced efficiently as well, even if snapshots are not consistent between the source and target. This is important for ensuring safe replication for volume trees with varying snapshot policies.

The default send/receive default flags can be changed in `zelta.env`:
```sh
ZELTA_SEND_FLAGS="-Lcp"
ZELTA_RECEIVE_FLAGS="-ux mountpoint"
ZELTA_INTR_FLAGS="-i"
ZELTA_DEPTH=""
```


## OPTIONS

**-i:** This is the default mode. Using the `zfs send -i` option, only replicate the latest stream from the source to the target.

**-I** replicate intermediate incremental streams from the source and target's matching dataset to the newest. This option is ignored if the target doesn't exist, so be sure to include **-R** if you intend to retain snapshot history for new replications.

**-n** Run with dry run mode. Don't replicate, but show `zfs` commands that would be run and report expected transfer sizes.

**-j** Produce JSON output for the replication job, suppressing all other output. Stream names and error messages will be included in lists inside the JSON block. Incremental streams will be listed in the format: *@earliest-snapshot::volume@latest-snapshot*

**-q** Suppress most output and display only errors.

**-R** Passes `-R` to the `zfs send` commands. If the target doesn't exist, all earlier streams and children will be replicated. If the target does exist, use `zfs send`'s recursive replication stream. If source snapshots are always made recursively and consistently, using **-Rd1** for incremental streams will be more efficient because it will limit `zfs list` operations.

**-z** "Zelta pipe" simple output, useful in conjunction with other command line tools like `zelta backup`. Displays errors and then a status message of four numbers separated by spaces:

        #received bytes time error_code

**-v** Enable verbose output for detailed information during operation.

**-d #** Limits the depth of the `zfs list` operation, thereby changing the replication depth as well. Note that if using **zelta sync -R**, -R will also be passed to `zfs send` which will attempt to replicate children.


## EXAMPLES

**Local synchronization:** Synchronize a snapshot from a local source dataset to a local target dataset.

```sh
zelta sync tank/source_dataset tank/target_dataset
```

**Create a new backup:** Replicate a snapshot from a remote source to a local target volume.

```sh
zelta sync -R remote_host:tank/source_dataset tank/target_dataset
```

**Sync as much as possible to a remote host:** Use `zfs send -R` and `-I` to ensure the history of snapshots is transferred for new streams and intermediate incremental streams for existing streams. Without `-d`, `zelta sync` will check for new children of the source and replicate them.

```sh
zelta sync -IR tank/source_dataset user@host2:tank/target_dataset
```