> Standard variables, directories and commands

# sx.settings (Dynamic Directives)
The _Dynamic Directives_ are parts of the `sx.settings`, which you can and maybe should change/adapt on your own requirement.

## `Domain`
> You can download and install the backup scripts an different servers with the same backup destination folder (i. e. by shared NSF mounts). With the `Domain` directive, you backup jobs will sync into a sub folder named this domain.

## `LogServer`
> It's recommended to have a log server, where you can log to. If you don't want log to a remote server, you can edit and change the `Netlog` directive with a log command for local logging (or redirect the output to `/dev/null`, or set the `Netlog` directive to ``, Note: it's not tested).

## `MonServer`
> If you want to check you backup runs, you can write you status to a remote server, where a monitoring instance has access to. On every backup run, the result (`OK` or `FAIL`) of each backup job will be written into its status file (locate with the `StatusPath_Incr` and `StatusPath_Full` directive). Also the full backup run writes his status in its own status file. In case of icinga or nagios, you check command could be:<br/>
> `/usr/lib/nagios/plugins/check_files -D /path/to/StatusFiles -F "*" -a 100800,108000 -s 2,2` with a warning state with more as 100800 seconds, critical more as 108000 seconds and a allowed size of 2 Bytes (it means `OK`).

## `BUser`
> This is the _Backup User_ for all remote (Rsync) _Backup Jobs_, where using the SSH key. If you want to use a different user as root, you have to change this directive and install the public key on the remote server into the specified user.

## `DIR_Base`
> The _Base Directory_ depends on where you install this program, you have to adapt this directive to the path name, where the Master-Script is located.

## `DIR_Backup`
> That's the _Base Directory_, where the _Incremental Backup_ (`latest`) and _Full Backup_ (`snapshots`) you want to take place. This variable is not used by any script. It's only the base prefix for the next three DIR-directives `DIR_Stat`, `DIR_Incr` and `DIR_Full`.

## `DIR_Stat`
> The _Status Directory_ has the _Status Files_ of every single corresponding _Backup Job_, included the _Full Backup_. This files are important for the _Backup Jobs_ itself and the _Shutdown Script_. With this files, the _Master Script_ knows, that he is already `running` (so the Cronjob can't start the script again) and the _Shutdown Script_ knows, that the _Master Script_ has `completed` (so he can shutdown the backup server and set the status to `finished`).

## `DIR_Incr`
> The _Incremental Directory_ tells the `Templates` (`sx.do-special-backup`, `sx.do-remote-backup` and `sx.do-local-backup`), where the _Incremental Backup_ has to take place.

## `DIR_Full`
> The _Full Backup Directory_ tells the `Template` (only `sx.do-full-backup`), where the _Full Backup_ has to take place.

## `Netlog`
> The _Logging Command_ sends every step of every _Backup Jobs_ to a _Log Server_, or if need to a local _Logfile_.<br/>
> Default: `/bin/logger -n $LogServer -P 514 -d --rfc3164`

## `NL_TXT_*`
All variables with prefix `NL_TXT_` represents a standardized Netlog Text output (output to logfiles):
> `_OK`: Logtext output prefix, if a job completed successfully. Default: `- [ OK ] Backup:'`<br/>
> `_INIT`: Logtext output prefix, if a job starts. Default: `- [INIT] Backup:`<br/>
> `_FAIL`: Logtext output prefix, if a job finished uncompleted . Default: `- [FAIL] Backup:`<br/>
> `_NOGO`: Logtext output prefix, if the destination doesn't have enough free space. Default: `- [NOGO] Full-Backup:`<br/>
> `_CRIT`: Logtext output prefix, if the delete process counts breaks the maximum. Default: `- [CRIT] Full-Backup:`<br/>
> `_DONE`: Logtext output prefix, if the delete job completed successfully with reaching enough free space. Default: `- [DONE] Full-Backup:`

## `SSH_Key_Name`
> First step before execute the _Master Script_, some configurations on the remote server where you want to backup is necessary. Make a _SSH Key Pair_ without passwort (with `ssh-keygen`) and install (copy) the public key (ends with .pub) into the `authorized_keys` file locate in `~/.ssh` on the remote server. Keep care about the private key file (same name, but without the `.pub` extension). It is extremely important and should not be placed anywhere else (except perhaps in Password Manager Tools). For those who are a bit inexperienced with SSH keys: THIS private key file is like a password. If you have this file, you can log in to the corresponding server without a password. Store it on the backup server, so the _Master Script_ (and you as user root) have access to the file.<br/>
> Default: `id_rsa`

## `SSH_Key_Path`
> The path to the private key file.<br/>
> Default: `/root/.ssh`

## `SSH_Key`
> The full file name of the private key file.<br/>
> Default: `$SSH_Key_Path/$SSH_Key_Name`

## `SSH_CMD`
> The SSH command to login with the private key file.<br/>
> Default: `/bin/ssh -i $SSH_Key`

## `MonitoringPath_*`
Directory on a remote server, who get files for each single backup job with the status result `OK` or `FAIL`. Default: all status files are in the same directory.
> Files with `_` as prefix indicates remote, special and local backup jobs.<br/>
> Files without `_` as prefix starts with `fullbackup_` as prefix and indicates the status file of the full backup job.<br/>
> Files with `_` and two same names indicates a local baclup run.<br/>
> However, if you need a separation of the full backups run from the incremental backup jobs, you can implement this using the variables `MonitoringPath_Full` and `MonitoringPath_Incr`.<br/>
Default: `/var/www/backups`

## `CMD_Stat`
> That's the command to write the status value `OK` or `FAIL` into the corresponding status file.<br/>
> Default: `$SSH_CMD -l $BUser $MonServer"`

# sx.settings (Static Directives)
The _Static Directives_ are parts of the `sx.settings`, which you can but not should change/adapt on your own requirement.

## `Host`
> The hostname of the backup server.<br/>
> Default: `hostname`

## `SSH_Key_Opt`
> This is the necessary option for `rsync`, so he can connect via `ssh` to a remote server to execute his backup job. <br/>
> Default: `-e $SSH_CMD`

## `CMD_Sync`
> These are the standard parameter for `rsync`. More information? See: `rsync --help`.<br/> 
> Default: `/usr/bin/rsync --mkpath --exclude="lost+found" -Pav`

## `buffer`
> Usually, the destination of a _Full Backup_ is almost full. It's not, it's a matter of time. So, this situation should be a de facto standard. If you void to delete a snapshot every week, month, year or what ever, a _Delete Job_ can do that for you. A little bit of buffer space at the destination should be there, to make sure, to have free space at the destination, while the amount of data rise up at the source and the sync is running.<br/>
> Default: `10485760` (=10G)

## `DIR_Temp`
> The _Template Directory_, where the Templates are located. These are used by the _Backup Jobs_ located in the _Jobs Directory_.<br/>
> Default: `$DIR_Base/Templates`

## `DIR_Jobs`
> The _Jobs Directory_, where the Jobs are located. This is used by the _Master_Script_ located in de _Base Directory_. The _Backup Jobs_ are using _Templates_ located in the _Template Directory_.<br/>
> Default: `$DIR_Base/Jobs`

## `CMD_R`
> Template for _Remote Backups_.<br/>
> Default: `$DIR_Temp/sx.do-remote-backup`

## `CMD_L`
> Template for _Local Backups_.<br/>
> Default: `$DIR_Temp/sx.do-local-backup`

## `CMD_S`
> Template for _Special Backups_. Nearly the same as _Remote Backups_, but it's using the `Exclude` directory.<br/>
> Default: `$DIR_Temp/sx.do-special-backup`

## `CMD_F`
> Template for _Full Backup.<br/>
> Default: `$DIR_Temp/sx.do-full-backup`

## `Script_PF`
> The _Script Prefix_ is used by the _Master Script_ to locate and execute the _Slave Scripts_.
> Default: `sx.do-backup_`

# `sx.ips`
List of host names and its IP addresses (i. e.):<br/>
```
#!/bin/bash
declare -A IP
IP[monitor]='192.168.1.100'
IP[nfs]='192.168.2.100'
```


# `sx.jobs`
List of _Job Names_ and its server (i. e.):<br/>
```
#!/bin/bash

KEY=(
'monitor_icinga'
'nfs_config'
'fullbackup'
)

declare -A Descr

Descr[monitor_icinga]='@monitor - Backup of icinga config'
Descr[nfs_config]='@nfs - Backup of NFS config'
Descr[fullbackup]='Full backup'
```
