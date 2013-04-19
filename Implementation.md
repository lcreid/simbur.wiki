# Overview
The general model is client and server, like most systems. But the client is responsible for much more than in a traditional backup system. Both have to support a relatively modern version of rsync (I've tested with 3.06 and 3.07). The server needs to support sudo. 

It's scripted in bash, as a simple, lowest-common-denominator programming language for *nix.

# Server
If a client computer wants to use a server for backup, it has to first enroll on the server. The enroll process creates a user on the backup server with the same name as the hostname of the client computer. It also generates a DSA public-private key pair, and puts the public key in the ~/.ssh/authorized_keys file of the client computer's user on the backup computer.

## Directories and Files
```
/etc/simbur - configuration directory
/etc/simbur/server.conf - server configuration file
/usr/local/lib/simbur - executables directory
/etc/sudoers.d/simbur-server - allow backup users to sudo certain commands without a password
~client-computer-hostname - home directory and location of the backups for a single client computer
```
### server.conf
```
BACKUP_ROOT=_root directory for all backups (a big filesystem), aka location of backup user home directories._
NO_PURGE_WINDOW=_time for which backups are kept, #[dw]._
```
# Client
## Directories and Files
```
/etc/simbur - configuration directory
/etc/simbur/client.conf - client configuration file
/etc/simbur/exclude.conf - file of patterns to exclude
/etc/simbur/backup-server_dsa - private key file for this client's user on the backup server
```
### client.conf
```
BACKUP_TARGET=_host name of backup server_
BACKUP_SOURCE=_path to root directory of tree to be backed up
```
### exclude.conf
This file is passed directly to rsync to exclude certain files and directories from the backup. The distributed file has an appropriate list of configurations for a Linux Mint 13 desktop.