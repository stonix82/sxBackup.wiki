> aka Slave Scripts

This directory contains all _Backup Jobs_ (Slave Scripts). The name syntax is important for the _Master Script_, to find the Job. It's a construct with 4 sub strings:
1. _Script Prefix_ defined in `Script_PF` (Default: `sx.do-backup_` configured in `Config/sx.settings`)
1. _Server Name_
1. _Underscore_ and
1. _Job Name_.

For example:
* _Server Name_: `monitor`
* _Job Name_: `icinga`


This caused:
* a _Slave Script File_ with name: `sx.do-backup_monitor_icinga` locate in the `Jobs`-directory
* a _Exclude File_ with name: `monitor_icinga` locate in the `Exclude`-directory if using the Template `sx.do-special-backup`

Example for _Slave Script File_ `sx.do-backup_monitor_icinga`:
```
#!/bin/bash

. /root/Scripts/Backup/Config/sx.settings

H="monitor"
N="icinga"

S="/etc/icinga"
D="/etc/"

$CMD_S $H $N $S $D
```
