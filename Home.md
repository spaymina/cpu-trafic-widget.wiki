Top floating window instead of a widget (rooted Android devices only).

`su -c "appops set sk.sysmonitor.app SYSTEM_ALERT_WINDOW allow"`

`su -c "/system/bin/am startservice --ez overlay true sk.sysmonitor.app/sk.gpswidget.app.SysMonitorService"`
