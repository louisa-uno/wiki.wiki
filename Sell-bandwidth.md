Good ones:
- [Honeygain](https://dashboard.honeygain.com/)
- [IPRoyal](https://pawns.iproyal.com/)
- [Peer2Profit](https://peer2profit.com/dashboard)
- [PacketStream](https://packetstream.io/dashboard)
- [EarnApp](https://earnapp.com/dashboard)
- [Income Spider](https://income.spider.dev/dashboard)

Bad ones:
- [Nanowire](https://nanowire.com/)

# Installation & Scripts:

## IPRoyal

### Download:
https://github.com/IPRoyal/pawns-cli/blob/main/readme.md

### Start once:
```sh
/home/dietpi/IPRoyal -email=email -password=password -device-name=DietPi -accept-tos
```
### Start as service:

IPRoyal.service file:
`sudo nano /etc/systemd/system/IPRoyal.service`
```
[Unit]
Description=IPRoyal proxy worker
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=300
User=dietpi
ExecStart=/home/dietpi/IPRoyal -email=email -password=password -device-name=DietPi -accept-tos

[Install]
WantedBy=multi-user.target
```

* Enable `sudo systemctl enable IPRoyal.service`
* Reload `sudo systemctl daemon-reload`
* Start `sudo systemctl start IPRoyal.service`
* Status `sudo systemctl status IPRoyal.service`
* Stop `sudo systemctl stop IPRoyal.service`