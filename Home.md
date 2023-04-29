# Base Directory (root Directory)
Inside the base directory you can find 3 Bash scripts:

| <code>sx.do-backup</code> | <code>sx.do-delete</code> | <code>sx.do-shutdown</code> |
| --------------------------|---------------------------|-----------------------------|
| Master-Script             | Delete-Script             | Shutdown-Script             |

### sx.do-backup
* Starts the slave scripts in the <code>Job</code>-Directory
* Writes <code>OK</code> or <code>FAIL</code> into Status-Files locate in <code>/backup/status/</code> (configurable)
* Reports (logging) to a Log Server

### sx.do-delete
* Checks during the weekly backup run, if enough free space is available at the destination.
* If it's necessary, it deletes the oldest snapshots,and checks once again, if free space is available.
* Repeats that procedure 5 times at maximum and reports an error message if repeats breaks the maximum.

### sx.do-shutdown
* Reads the local status files of the slave scripts.
* If all backups runs are completed successfully, this script shutdown the server (if no user is logged in).
* Direct before shutdown the server, all status files content will set to <code>WAITING</code> and the overall status file will set to <code>finished</code>.

## Directory <i><b>Config</b></i> (Variables)


## Directory <i><b>Exclude</b></i> (Exeptions)

## Directory <i><b>Jobs</b></i> (Backup Jobs)

## Directory <i><b>Templates</b></i> (aka Wrapper)