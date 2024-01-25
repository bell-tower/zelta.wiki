# Back up one local pool to another

Given a precious pool called `zroot` and a secondary pool called `opt`:

```sh
zelta backup zroot opt/Backups/zroot
```

To perform this action every night at midnight, put the same command in cron via `crontab -e`:

```
@daily zelta backup zroot opt/Backups/zroot
```


# Example: Keep the instances on two servers in sync regardless of which server the instance is running on (automatic instance migration)

A server called zelta-test-1 has 4 jails in `zroot/jail`. We want them to sync to `zelta-test-2:zroot/jail` bidirectionally, based on where the jail is started. This example is an attempt to provide the minimum code to do that.

### zelta.conf
```yaml
LetsGo:
  zelta-test-1:
  - zroot/jail: zelta-test-2:zroot/jail
  zelta-test-2:
  - zroot/jail: zelta-test-1:zroot/jail
```

### sentinel.sh

This script could be run on either of the servers, or a third "tie breaker" server that could handle exceptions.

```sh
INSTANCES="zroot/jail/inst1 zroot/jail/inst2 zroot/jail/inst3 zroot/jail/inst4"
RETENTION_POLICY='--2d'
TIME_FORMAT='date +%Y-%m-%d_%H.%M.%S'
SNAP=$($TIME_FORMAT)$RETENTION_POLICY
ssh zelta-test-1 "zfs list -Hpr -oname,written $INSTANCES |
        awk '{if (\$2) print \$1}' | \
        xargs -n1 -I% zfs snapshot %@$SNAP"
ssh zelta-test-2 "zfs list -Hpr -oname,written $INSTANCES |
        awk '{if (\$2) print \$1}' | \
        xargs -n1 -I% zfs snapshot %@$SNAP"
zelta
```


## Usage

Run the `sentinel` process frequently to keep the servers in sync to optimize for your expected RPO.

To safely cutover a VM or container, unmounting it after shutting down. Once unmounted or set to readonly, run your `sentinel` manually to snapshot and sync one last time.

To cause a VM or container to sync, simply mount and start it. Any changes to the instance will increment the `written` flag, causing the `sentinel` to snapshot and replicate it.


### Output

On zelta-test-1, we've started inst1, inst2, and inst4.

We've started inst3, stopped it, and restarted it on zelta-test-2, and back again.

Zelta is able to thread the changes back and forth successfully, regardless of where the instances are running.

```sh
LetsGo
  zelta-test-1
    zroot/jail: 234K: ✔ transferred in 1.78s
  zelta-test-2
    zroot/jail: 32K: ✔ transferred in 0.57s
LetsGo
  zelta-test-1
    zroot/jail: 238K: ✔ transferred in 1.82s
  zelta-test-2
    zroot/jail: 78K: ✔ transferred in 0.65s
LetsGo
  zelta-test-1
    zroot/jail: 234K: ✔ transferred in 1.7s
  zelta-test-2
    zroot/jail: 78K: ✔ transferred in 0.63s
```


### To-do

Ideally we need a sentinel process to do a few more things.
* Avoid overlapping of snapshotting and syncing jobs, e.g., `pgrep zfs || [run snapshot process]`
* For additional backups servers, we'd want to skip replicating the continuous snapshots. To do this, we could add a snapshot prediction mechanism in Zelta.
* Simplify resolution of "split brain" scenarios, or protect against snapshot writes when the instance is off on a given host, e.g., add readonly flags or unmount instance volumes not in use. 