Create a user named `ntpd` and and add the following system service configuration to `/lib/systemd/system/ntpd.service`:
```ini
[Unit]
Description=National Training Platform (Daemon)
ConditionPathExists=/home/ntpd/daemon
After=network.target

[Service]
Type=simple
User=ntpd
Group=ntpd
LimitNOFILE=1024
Restart=on-failure
RestartSec=10
startLimitIntervalSec=60
TimeOutStopSec=300
WorkingDirectory=/home/ntpd/daemon
ExecStart=/home/ntpd/daemon/ntpd

PermissionsStartOnly=true
ExecStartPre=/bin/mkdir -p /var/log/ntpd
ExecStartPre=/bin/chown root:adm /var/log/ntpd
ExecStartPre=/bin/chmod 755 /var/log/ntpd
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=ntpd
[Install]
WantedBy=multi-user.target
```