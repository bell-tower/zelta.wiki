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