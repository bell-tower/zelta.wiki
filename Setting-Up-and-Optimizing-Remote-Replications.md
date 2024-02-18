# DRAFT


# Quick and Dirty

Zelta is designed to work well with privilege separation and without `root` access. However, some environments, such as local environments or those where the backup server is securely locked down, can be set up most simply by allowing direct root access from the machine running the `zelta` scripts.

### On your Zelta host, as root:
```sh
ssh-keygen
```
You can skip the password prompts if you believe the root home directory is secure. Make a note of the created *public* key file, e.g. `cat ~/.ssh/id_rsa.pub`. We'll need the contents pasted into each remote server.

### On each of your remote servers, as root:
Inside `/etc/ssh/sshd_config`, uncomment and change the line that says:
```
PermitRootLogin prohibit-password
```

Add the contents of the file to `root`'s `~/.ssh/authorized_keys` file:
```sh
mkdir ~/.ssh
chown 700 ~/.ssh
```
And then simply paste the contents of the above public keys file into `~/.ssh/authorized_keys`. 


# Introduction to ZFS Permissions

On your backup servers, create a backup user, which we will call "backupuser" user and give it access to replicate to your backup target, e.g., `zfs allow -u backupuser receive,mount,create,readonly backuppool`. Note that backupuser will not be able to receive any property it doesn't have permission to. Missing some permissions doesn't prevent a successful backup of data, but if you'd like to back up a default FreeBSD system with all properties, set these additional permissions: `canmount,mountpoint,setuid,exec,atime,compression`.

On your source servers (the servers with datasets you would like to back up) also create a backup user, and grant it access to send snapshots from your source dataset (or a parent dataset above your backup source dataset), e.g., `zfs allow -u backupuser send,snapshot,hold pool/stuff`.

Use SSH (key-based authentication)[https://docs.freebsd.org/en/books/handbook/security/#security-ssh-keygen] between your backup server and source servers. Make sure you can ssh from the machine you're running Zelta on to the others.