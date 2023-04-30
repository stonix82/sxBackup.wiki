# Base Directory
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
> You can download and install the backup scripts an different servers with the same backup destination folder (i. e. by shared NSF mounts). With the `Domain` directive, you backup jobs will sync into a sub folder named this domain.

**LogServer**:
> It's recommended to have a log server, where you can log to. If you don't want log to a remote server, you can edit and change the `Netlog` directive with a log command for local logging (or redirect the output to `/dev/null`, or set the `Netlog` directive to ``, Note: it's not tested).

**MonServer**:
> If you want to check you backup runs, you can write you status to a remote server, where a monitoring instance has access to. On every backup run, the result (`OK` or `FAIL`) of each backup job will be written into its status file (locate with the `StatusPath_Incr` and `StatusPath_Full` directive). Also the full backup run writes his status in its own status file. In case of icinga or nagios, you check command could be:<br/>
> `/usr/lib/nagios/plugins/check_files -D /path/to/StatusFiles -F "*" -a 100800,108000 -s 2,2` with a warning state with more as 100800 seconds, critical more as 108000 seconds and a allowed size of 2 Bytes (it means `OK`).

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
> The _Logging Command_ sends every step of every _Backup Jobs_ to a _Log Server_, or if need to a local _Logfile_.<br/>
> Default: `/bin/logger -n $LogServer -P 514 -d --rfc3164`

**SSH_Key_Name**:
> First step before execute the _Master Script_, some configurations on the remote server where you want to backup is necessary. Make a _SSH Key Pair_ without passwort (`ssh-keygen`) and install (copy) the public key (ends with .pub) into the `authorized_keys` file locate in `~/.ssh` on the remote server. Keep care about the private key file (same name, but without the `.pub` extension). It is extremely important and should not be placed anywhere else (except perhaps in Password Manager Tools). For those who are a bit inexperienced with SSH keys: The private key file is like a password. If you have this file, you can log in to the corresponding server without a password. Store it on the backup server, so the _Master Script_ (and you as user root) have access to the file.<br/>
> Default: `rsa_key`

**SSH_Key_Path**:
> The path to the private key file.<br/>
> Default: `/root/.ssh`

**SSH_Key**:
> The fully file name of the private key file.<br/>
> Default: `$SSH_Key_Path/$SSH_Key_Name`

**SSH_CMD**:
> The SSH command to login with the private key file.<br/>
> Default: `/bin/ssh -i $SSH_Key`

**StatusPath_Incr**:
> With the _Monitoring Status Path_ of every corresponding _Incremental Backup Job_, a monitoring server (i. e. nagios, icinga, etc.) can check the files. Every file should have the content `OK` and not more be older as the timespan between the Cronjob runs.<br/>
> Default: `/path/to/job/status`

**StatusPath_Full**:
> Same as above see the `StatusPath_Incr` directive, but the timespan between the _Full Backup Job_ runs it's a different value. He runs every week on Monday, so the monitoring check command is not the same as the other Backup Jobs.<br/>
> Default: `/path/to/fullbackup/status`

**CMD_Stat**:
> That's the command to write the status value `OK` or `FAIL` into the corresponding status file.<br/>
> Default: `$SSH_CMD -l $BUser $MonServer"`


## Directory `Exclude` (Exeptions)

## Directory `Jobs` (Backup Jobs)

## Directory `Templates` (aka Wrapper)