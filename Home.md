# Base Directory (root Directory)
Inside the base directory you can find 3 Bash scripts:

| `sx.do-backup`  | `sx.do-delete`  | `sx.do-shutdown`  |
| --------------- | --------------- | ----------------- |
| _Master Script_ | _Delete Script_ | _Shutdown Script_ |

and 4 directories:

| `Config`                                | `Exclude`                 | `Jobs`           | `Templates`             |
| --------------------------------------- | ------------------------- | ---------------- | ----------------------- |
| Standard vars, directories and commands | Used by _Special Backups_ | _Slave Scripts_  | Used by _Slave Scripts_ |

## sx.do-backup
* This is what have to execute (i. e. by Cronjob)
* Starts the _Slave Scripts_ located in the `Jobs`-Directory
* Writes `OK` or `FAIL` into the corresponded _Status Files_ located in `/backup/status/` (configured by variable `DIR_Stat` in `sx.settings`)
* Reports (logging) to a _Log Server_

## sx.do-delete
* This is what don't have to execute. This is executed by the _Master Script_.
* It's checks the destination, if free space is available.
* It's not enough free space available, it will delete the oldest _Snapshot_ inside the `snapshots`-directory, and checks once again.
* Repeats that procedure 5 times at maximum and reports an error message, if repeats breaks the maximum.


## sx.do-shutdown
* This is what you can execute by Cronjob, if you want to shutdown the server after the backup run.
* Reads the local status files of the _Slave Scripts_.
* If all _Backup Jobs_ are completed successfully, this script shutdown the server (if no user is logged in).
* Direct before shutdown the server, the content of all _Status Files_ will set to `WAITING` and the _Overall Status File_ will set to `finished`.


## Directory `Config` (Variables)

### `sx.settings`
**Domain**:
> You can download and install the backup scripts an different servers with the same backup destination folder (i. e. by shared NSF mounts). With the <code>Domain</code> directive, you backup jobs will sync into a sub folder named this domain.

**LogServer**:
> It's recommendet to have a log server, where you can log to. If you don't want log to a remote server, you can edit and change the <code>Netlog</code> directive with a log command for local logging (or redirect the output to <code>/dev/null</code>, but it's not tested).

**MonServer**:
> If you want to check you backup runs, you can write you status to a remote server, where a monitoring instance as access to. On every backup run, the result (<code>OK</code> or <code>FAIL</code>) of each backup job will be written into its status file. Also the full backup run writes his status in its own status file. In case of icinga or nagios, you check command could be: <code>/usr/lib/nagios/plugins/check_files -D /path/to/StatusFiles -F "*" -a 100800,108000 -s 2,2</code> with a warning state with more as 100800 seconds, critical more as 108000 seconds and a allowed size of 2 Bytes (it means <code>OK</code>).

**BUser**:
> This is the _Backup User_ for all remote (Rsync) _Backup Jobs_, where using the SSH key. If you want to use a different user as root, you have to change this directive and install the public key on the remote server into the specified user.

**DIR_Base**:
> The _Base Directory_ depends on where you install this program, you have to adapt this directive to the path name, where the Master-Script is located.

**DIR_Backup**:
> That's the _Base Directory_, where the _Incremental Backup_ (`latest`) and _Full Backup_ (`snapshots`) you want to take place. This variable is not used by any script. It's only the base prefix for the next three DIR-directives `DIR_Stat`, `DIR_Incr` and `DIR_Full`.

**DIR_Stat**:
> The _Status Directory_ has the _Status Files_ of every single corresponding _Backup Job_, included the _Full Backup_. This files are important for the _Backup Jobs_ itself and the _Shutdown Script_. With this files, the _Master Script_ knows, that he is already `running` (so the Cronjob can't start the script again) and the _Shutdown Script_ knows, that the _Master Script_ has `completed` (so he can shutdown the backup server and set the status to `finished`).

**DIR_Incr**:
> The _Incremental Directory_ tells the `Templates` (`sx.do-special-backup`, `sx.do-remote-backup` and `sx.do-local-backup`), where the _Incremental Backup_ has to take place.

**DIR_Full**:
> The _Full Backup Directory_ tells the `Template` (only `sx.do-full-backup`), where the _Full Backup_ has to take place.

**Netlog**:
> 

**SSH_Key_Name**:
> Default: `rsa_key`

**SSH_Key_Path**:
> Default: `/root/.ssh`

**SSH_Key**:
> Default: `$SSH_Key_Path/$SSH_Key_Name`

**SSH_CMD**:
> Default: `/bin/ssh -i $SSH_Key`


## Directory `Exclude` (Exeptions)

## Directory `Jobs` (Backup Jobs)

## Directory `Templates` (aka Wrapper)