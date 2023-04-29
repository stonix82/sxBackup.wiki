# Base Directory (root Directory)
Inside the base directory you can find 3 Bash scripts:

| <code>sx.do-backup</code> | <code>sx.do-delete</code> | <code>sx.do-shutdown</code> |
| --------------------------|---------------------------|-----------------------------|
| Master-Script | Delete-Script | Shutdown-Script
| * Startet die Slave-Programme<br/>* Schreibt <code>OK</code> oder <code>FAIL</code> in die lokalen Status-Dateien in <code>/backup/status/</code><br/>* Berichtet (loggt) an einen Log-Server | * Überprüft, beim wöchentlichen Voll-Backup, ob genügend Speicherplatz auf dem Ziel vorhanden ist.<br/>* Löscht das ältesten Snapshot und überprüft erneut die Speicherplatzverfühbarkeit.<br/>* Wiederholt den Vorgang bis zu 5 Mal und gibt bei Überschreitung einen Fehler aus. |* Wertet die lokalen Status-Dateien der Slave-Scripte aus<br/>* |Sind alle Backups erfolgreich durchgelaufen, fährt das Script den Server wieder runter.<br/>* Unmittelbar vor dem Herunterfahren setzt er die Status-Dateien auf <code>WAITING</code> und den Gesamtstatus auf <code>finished</code><br/>|

## Directory <i><b>Config</b></i> (Variables)


## Directory <i><b>Exclude</b></i> (Exeptions)

## Directory <i><b>Jobs</b></i> (Backup Jobs)

## Directory <i><b>Templates</b></i> (aka Wrapper)