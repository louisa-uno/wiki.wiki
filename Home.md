[PC-Louis Geizhals](https://geizhals.de/wishlists/2829123)

# Portainer
https://portainer.louis45.de http://192.168.178.188:9000
```
docker run -d -p 9000:9000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```
# [Adguard Home](https://github.com/Luois45/wiki/blob/main/adguardhome.yml)
https://adguard.louis45.de https://192.168.178.188:2443 http://192.168.178.188:280
# [Bitwarden/Vaultwarden](https://github.com/Luois45/wiki/blob/main/bitwarden.yml)
https://bitwarden.louis45.de http://192.168.178.188:480
# [Flame](https://github.com/Luois45/wiki/blob/main/flame.yml)
https://flame.louis45.de http://192.168.178.188:5005
# [Uptime Kuma](https://github.com/Luois45/wiki/blob/main/uptime-kuma.yml)
https://uptime-kuma.louis45.de http://192.168.178.188:3001
# [Dash.](https://github.com/Luois45/wiki/blob/main/dashdot.yml)
https://dashdot.louis45.de http://192.168.178.188:3301
# [VRC-Avatars](https://github.com/Luois45/wiki/blob/main/vrc-avatars.yml)
https://phpmyadmin.louis45.de http://192.168.178.188:58080
# [Dozzle](https://github.com/Luois45/wiki/blob/main/dozzle.yml)
https://dozzle.louis45.de http://192.168.178.188:48080
# [DiscordShopBot](https://github.com/Luois45/wiki/blob/main/discordshopbot.yml)
http://192.168.178.188:13307
# [Selenoid UI](https://github.com/Luois45/wiki/blob/main/selenoid-ui.yml)
http://192.168.178.188:4445

/mnt/docker-volumes/selenoid-config/browsers.json
```json
{
	"firefox": {
		"default": "latest",
		"versions": {
			"latest": {
				"image": "selenoid/firefox",
				"port": "4444",
				"path": "/wd/hub",
				"tmpfs": {"/tmp":"size=512m"}
			}
		}
	},
	"chrome": {
		"default": "latest",
		"versions": {
			"latest": {
				"image": "selenoid/chrome",
				"port": "4444",
				"tmpfs": {"/tmp":"size=512m"}
			}
		}
	}
}
```
# [Webshare-Proxy-IP-Updater](https://github.com/Luois45/wiki/blob/main/webshare-proxy-ip-updater.yml)
# [ESPHome](https://github.com/Luois45/wiki/blob/main/esphome.yml)
http://192.168.178.188:6052
# [Home Assistant](https://github.com/Luois45/wiki/blob/main/homeassistant.yml)
https://homeassistant.louis45.de http://192.168.178.189:8123
# [nginx-proxy-manager](https://github.com/Luois45/wiki/blob/main/nginx-proxy-manager.yml)
https://nginx-proxy-manager.louis45.de http://192.168.178.188:81
# [Torrents](https://github.com/Luois45/wiki/blob/main/torrents.yml)
- Sonarr: http://192.168.178.188:8989
- Radarr: http://192.168.178.188:7878
- Jackett: http://192.168.178.188:9117
- qBittorrent: http://192.168.178.188:8080
- Jellyseerr: https://jellyseerr.louis45.de http://192.168.178.188:5055
- Bazarr: http://192.168.178.188:6767
- Tdarr: http://192.168.178.188:8265
- Readarr: http://192.168.178.188:8787
- Plex: https://plex.louis45.de http://192.168.178.188:32400
- Jellyfin: https://jellyfin.louis45.de http://192.168.178.188:8096
- Kavita: http://192.168.178.188:5000
# Octoprint
http://192.168.178.188:580
```
docker run -d -v /mnt/raid1/docker-volumes/octoprint:/octoprint --device /dev/ttyUSB0:/dev/ttyUSB0 --device /dev/video0:/dev/video0 -e ENABLE_MJPG_STREAMER=true -p 580:80 --name octoprint --restart unless-stopped octoprint/octoprint
```
# [n8n](https://github.com/Luois45/wiki/blob/main/n8n.yml)
http://192.168.178.188:5678
# [GitLab](https://github.com/Luois45/wiki/blob/main/gitlab.yml)
http://192.168.178.188:380
# [epicgames-freegames](https://github.com/Luois45/wiki/blob/main/epicgames-freegames.yml)
https://epicgames-freegames.louis45.de http://192.168.178.188:3030

/mnt/raid1/docker/volumes/selenoid-config/browsers.json
```json
{
  "runOnStartup": true,
  "cronSchedule": "0 * * * *",
  "logLevel": "info",
  "webPortalConfig": {
    "baseUrl": "https://epicgames-freegames.louis45.de",
  },
  "accounts": [
    {
      "email": "!!!CENSORED!!!",
      "password": "!!!CENSORED!!!",
      "totp": "!!!CENSORED!!!"
    },
  ],
  "notifiers": [
    {
      "type": "discord",
      "webhookUrl": "!!!CENSORED!!!",
      "mentionedUsers": ["!!!CENSORED!!!"],
    },
  ],
}
```
# [mosquitto](https://github.com/Luois45/wiki/blob/main/mosquitto.yml)
/mnt/raid1/docker/volumes/mosquitto-config/mosquitto.conf
```
listener 1883
allow_anonymous true
```
# docker-ripper
http://192.168.178.188:28080
```
docker run -d --name="Ripper" -v /mnt/raid1/docker/volumes/docker-ripper-config:/config -v /mnt/raid1/nextcloud/louis/files/Medien/Filme-dvd-ripper:/out:rw -p 28080:9090 --device=/dev/sr0:/dev/sr0 --device=/dev/sg2:/dev/sg0 --privileged rix1337/docker-ripper:manual-latest
```
# cupholder
http://192.168.178.188:3280
```
docker run -d --device /dev/cdrom:/dev/cdrom -p 3280:3280 --restart unless-stopped --name cupholder luois45/cupholder
```
# ripperstore-credits-bot
```
docker run -d --restart unless-stopped --name ripperstore-credits-bot ripperstore-credits-bot
```
# [gitea](https://github.com/Luois45/wiki/blob/main/gitea.yml)
https://gitea.louis45.de http://192.168.178.188:3000
# [whats-up-docker](https://github.com/Luois45/wiki/blob/main/whats-up-docker.yml)
http://192.168.178.188:63000
# [Nextcloud](https://github.com/Luois45/wiki/blob/main/nextcloud.yml)
https://nextcloud.louis45.de http://192.168.178.188:980
# [ArchiSteamFarm](https://github.com/Luois45/wiki/blob/main/archisteamfarm.yml)
http://192.168.178.188:21242
# [openspeedtest](https://github.com/Luois45/wiki/blob/main/openspeedtest.yml)
https://openspeedtest.louis45.de http://192.168.178.188:3039
# [roundcube](https://github.com/Luois45/wiki/blob/main/roundcube.yml)
https://roundcube.louis45.de http://192.168.178.188:9001
# [ChangeDetection.io](https://github.com/Luois45/wiki/blob/main/changedetection.yml)
https://changedetection.louis45.de http://192.168.178.188:5096
# [Restreamer](https://github.com/Luois45/wiki/blob/main/restreamer.yml)
https://restreamer.louis45.de http://192.168.178.188:7080
# [HomeAssistant](https://github.com/Luois45/wiki/blob/main/homeassistant.yml)
http://192.168.178.188:8123
# HP ProCurve 2810 24G
[Quick Install Guide](http://ftp.hp.com/pub/networking/software/2810-QIG-June2006-59913844.pdf)
[Management and Configuration Guide](https://users.cs.fiu.edu/~mrobi002/HardwareLab/Switches/downloads/2810-ManualMgmtCfg-July2007-59914732.pdf)