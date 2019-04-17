Create a user named `hknd` and and add the following system service configuration to `/lib/systemd/system/hknd.service`:
```ini
[Unit]
Description=Haaukins (Daemon)
ConditionPathExists=/home/hknd/daemon
After=network.target

[Service]
Type=simple
User=hknd
Group=hknd
LimitNOFILE=1024

Restart=on-failure
RestartSec=10
StartLimitIntervalSec=60
TimeOutStopSec=300

WorkingDirectory=/home/hknd/daemon
ExecStart=/home/hknd/daemon/hknd

# make sure log directory exists and owned by syslog
PermissionsStartOnly=true
ExecStartPre=/bin/mkdir -p /var/log/hknd
ExecStartPre=/bin/chown root:adm /var/log/hknd
ExecStartPre=/bin/chmod 755 /var/log/hknd
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=hknd

[Install]
WantedBy=multi-user.target
```