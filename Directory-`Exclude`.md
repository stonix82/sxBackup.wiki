> Exceptions for _Special Backups_

The _Special Backup_ is nearly the same as the _Remote Backup_ Template, but with one addition: With the Template `sx.do-special-backup` you can list files and directories, which will ignore by `rsync`. Only thing you have to do is to make a file in den `Exclude`-Directory with filename _Server Name_, _Underscore_, _Job Name_ (`servernameX_jobnameY`). So, the exception will applied to the remote server with name `servernameX` and it's job with the name `jobnameY`. For example the exclude file `monitor_icinga` located in `Exclude`-Directory with content:<br/>
```
*/modules/*
*/stylesheets/*
```
... will ignore all directories named `modules` and `stylesheets`.
