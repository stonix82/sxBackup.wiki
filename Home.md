# Base Directory (root Directory)
Inside the base directory you can find 3 Bash scripts:

| <code>sx.do-backup</code> | <code>sx.do-delete</code> | <code>sx.do-shutdown</code> |
| --------------------------|---------------------------|-----------------------------|
| Master-Script             | Delete-Script             | Shutdown-Script             |

and 4 directories:

| <code>Config</code>               | <code>Exclude</code> | <code>Jobs</code> | <code>Templates</code> |
| --------------------------------- | -------------------- | ----------------- | ---------------------- |
| Standard variables and directives | Exceptions for Rsync | Slave-Scripts     | Used by Slave-Scripts  |

## sx.do-backup
* Starts the slave scripts in the <code>Job</code>-Directory
* Writes <code>OK</code> or <code>FAIL</code> into Status-Files locate in <code>/backup/status/</code> (configurable)
* Reports (logging) to a Log Server
* This is what you have to execute (i. e. by Cronjob)

## sx.do-delete
* Checks during the weekly backup run, if enough free space is available at the destination.
* If it's necessary, it deletes the oldest snapshots,and checks once again, if free space is available.
* Repeats that procedure 5 times at maximum and reports an error message if repeats breaks the maximum.
* This is what you don't have to execute. This runs by execute the master script.

## sx.do-shutdown
* Reads the local status files of the slave scripts.
* If all backups runs are completed successfully, this script shutdown the server (if no user is logged in).
* Direct before shutdown the server, all status files content will set to <code>WAITING</code> and the overall status file will set to <code>finished</code>.
* This is what you can execute by Cronjob, if you want to shutdown the server after the backup run.

## Directory <i><b>Config</b></i> (Variables)
### Server parameters
**Domain**:
> You can download and install the backup scripts an different servers with the same backup destination folder (i. e. by shared NSF mounts). With the <code>Domain</code> directive, you backup jobs will sync into a sub folder named this domain.

**LogServer**
> It's recommendet to have a log server, where you can log to. If you don't want log to a remote server, you can edit and change the <code>Netlog</code> directive with a log command for local logging (or redirect the output to <code>/dev/null</code>, but it's not tested).

**MonServer**
> If you want to check you backup runs, you can write you status to a remote server, where a monitoring instance as access to. On every backup run, the result (<code>OK</code> or <code>FAIL</code>) of each backup job will be written into its status file. Also the full backup run writes his status in its own status file. In case of icinga or nagios, you check command could be: <code>/usr/lib/nagios/plugins/check_files -D /path/to/StatusFiles -F "*" -a 100800,108000 -s 2,2</code> with a warning state with more as 100800 seconds, critical more as 108000 seconds and a allowed size of 2 Bytes (it means <code>OK</code>).

**BUser**
> This is the user for all remote Rsync backup jobs, where using the SSH key. If you wan't to use a different user as root, you have to change this directive and install the public key on the remote server into the specified user.

**DIR_Base**
> Depends on where you install this program, you have to adapt this directive to the path name, where the Master-Script is located.

**DIR_Backup**
> That's the base directory, where the incremental backup (latest) and full backup (snapshots) you want to take place.

## Directory <i><b>Exclude</b></i> (Exeptions)

## Directory <i><b>Jobs</b></i> (Backup Jobs)

## Directory <i><b>Templates</b></i> (aka Wrapper)