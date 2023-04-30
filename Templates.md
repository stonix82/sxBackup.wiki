> aka Wrapper

Per default, there are 4 Templates with different options:

| `sx.do-special-backup`     | `sx.do-remote-backup`     | `sx.do-local-backup`      | `sx.do-full-backup`       |
| -------------------------- | ------------------------- | ------------------------- | ------------------------- |
| Remote Backup with Exclude | Remote Backups            | Local Backups             | Full Backup               |
| Execute variable: `CMD_S`  | Execute variable: `CMD_R` | Execute variable: `CMD_L` | Execute variable: `CMD_F` |

Depend on the purpose, each script uses one of these templates.

# sx.do-special-backup
A _Slave Script_ with name `hostname1_jobname2` is using a _Special Backup_-Template to backup the `/home`-Directory from the server `hostname1`. It will ignore all files and directories from `Exclude/hostname1_jobname2`:
```
#!/bin/bash

. /root/Scripts/Backup/Config/sx.settings

H="hostname1"
N="jobname2"
S="/home"
D="/"

$CMD_S $H $N $S $D
```

# sx.do-remote-backup
A _Slave Script_ with name `hostname1_jobname1` is using a _Remote Backup_-Template to backup the `/var/www/html`-Directory from the server `hostname1`:
```
#!/bin/bash

. /root/Scripts/Backup/Config/sx.settings

H="hostname1"
N="jobname1"
S="/var/www/html"
D="/"

$CMD_R $H $N $S $D
```

# sx.do-local-backup
A _Slave Script_ with name `hostname2_jobname1` is using a _Local Backup_-Template to backup the `/etc`-Directory from his own local file system and labeling his job as `hostname2` (he doesn't make an remote connection to the `hostname2`):
```
#!/bin/bash

. /root/Scripts/Backup/Config/sx.settings

H="hostname1"
N="jobname1"
S="/etc"
D="/"

$CMD_L $H $N $S $D
```

# sx.do-full-backup
A _Slave Script_ with name `fullbackup` is using a _Full Backup_-Template to backup the `DIR_Incr` directory defined in `sx.settings` from his own local file system to the `DIR_Full`directory (also defined in `sx.settings`):
```
#!/bin/bash

. /root/Scripts/Backup/Config/sx.settings

H="backup"
N='fullbackup'

S="$DIR_Incr/"
D="$DIR_Full`date +%F`"

$CMD_F $H $N $S $D
```