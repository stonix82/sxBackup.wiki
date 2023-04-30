Inside the base directory there are 3 Bash scripts:

| `sx.do-backup`  | `sx.do-delete`  | `sx.do-shutdown`  |
| --------------- | --------------- | ----------------- |
| _Master Script_ | _Delete Script_ | _Shutdown Script_ |

and 4 directories:

| `Config`                                         |  `Jobs`                                          | `Templates`             | `Exclude`                   |
| ------------------------------------------------ | ------------------------------------------------ | ----------------------- | --------------------------- |
| Standard variables, directories<br/>and commands |  _Slave Scripts_ executed<br/>by the _Master Script_ | Used by _Slave Scripts_ | Only used by the<br/>Template _Special Backups_ |

## sx.do-backup
* This is what have to execute (i. e. by Cronjob)
* Starts the _Slave Scripts_ located in the `Jobs`-Directory
* Writes `OK` or `FAIL` into the corresponded _Status Files_.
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
* If you install and test the _Master Script_ and all runs successfully, you should shutdown the server by executing this script with `sx.do-shutdown force`, so the _Status Files_ will prepared with content `WAITING` and `finished` for the next (automatic) run. 