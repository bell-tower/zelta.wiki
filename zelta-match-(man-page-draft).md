## NAME

**zelta match, zmatch** - Compares source and target datasets for snapshot similarity.


## SYNOPSIS

**zelta match** *[-nvwz]* *[-d#]* [user@][host:]**source/dataset** [user@][host:]**target/dataset**


## DESCRIPTION

`zelta match` is used to compare snapshots between a source and a target ZFS dataset. This tool identifies the most recent matching snapshot, as well as the latest snapshot of a volume and its children. This is especially useful for assisting with replication operations, rollback operations, and confirming backups.

In interactive mode, child snapshot names are provided relative to the target dataset. It also reports on missing child volumes on the destination, matching snapshot names with different GUIDs, and newer target snapshots not present on the source.


## OPTIONS

**-d#**  Set the `zfs list` depth to the level indicated with `#`. The depth is unlimited by default. 

**n**  Show the `zfs list` commands instead of running them (dry run).

**v**  Verbose mode, provides detailed output. Implies -w.

**w**  Calculates the size of missing target snapshots using the "written" property.

**z**  Zelta pipe mode. This option provides a simplified output format suitable for shell scripting pipelines. It includes:
- **Real time of `zfs list` commands:**  Displayed as the first line in the format "source_time : target_time".
- **Missing parent volumes:**  Indicated by a single volume name.
- **Source-target pairs:**  Showcases a source snapshot and its corresponding target volume.
- **Incremental source-target group:**  Displays a matching snapshot along with a source-target pair, signifying an incremental transfer is needed.
 

## EXAMPLES

**Basic Comparison:** Compare snapshots between local source and target datasets.

```sh
zelta match tank/source_dataset tank/target_dataset
```

**Remote Comparison:** Compare snapshots and show the size in bytes of missing snapshots on the second system.

```sh
zelta match -v user@remote_host:tank/source_dataset user2@remote_host2:tank/target_dataset
```

**Quick backup integrity check:**  Show the top-level differences between two large trees of backups. 

```sh
zelta match -d2 backuphost:rust101/Backups rust000/Backups
```

**Dry Run:** Display the `zfs list` commands without executing them.

```sh
zelta match -n tank/source_dataset tank/target_dataset
```

## FILES
/usr/local/share/zelta: Default directory for Zelta ZFS replication scripts.
zelta-match.awk: AWK script for the zelta match command.


## AUTHORS
Daniel J. Bell - Developer of the Zelta ZFS replication suite.