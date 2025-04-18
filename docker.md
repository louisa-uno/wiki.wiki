## General
192.168.1.188 docker.local

## Container
### Portainer
https://portainer.louisa.uno https://docker.local:9443 https://192.168.1.188:9443
```bash
docker run -d -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```

### [Cloudflared](https://github.com/louisa-uno/wiki/blob/main/cloudflared.yml)

### [Traefik](https://github.com/louisa-uno/wiki/blob/main/traefik.yml)
https://traefik.louisa.uno https://192.168.1.188:81

(Create the traefik-public overlay network manually)

- [torrents](https://github.com/louisa-uno/wiki/wiki/torrents)
- [claim‐free‐steam‐packages](https://github.com/louisa-uno/wiki/wiki/claim%E2%80%90free%E2%80%90steam%E2%80%90packages)


### [dns - Adguard Home](https://github.com/louisa-uno/wiki/blob/main/adguardhome.yml)
https://dns.louisa.uno https://192.168.1.188:2443

### [pw - Bitwarden](https://github.com/louisa-uno/wiki/blob/main/bitwarden.yml)
https://pw.louisa.uno

### [Flame](https://github.com/louisa-uno/wiki/blob/main/flame.yml)
https://flame.louisa.uno

### [Dash.](https://github.com/louisa-uno/wiki/blob/main/dashdot.yml)
https://dashdot.louisa.uno

### [Dozzle](https://github.com/louisa-uno/wiki/blob/main/dozzle.yml)
https://dozzle.louisa.uno/

### [Selenoid UI](https://github.com/louisa-uno/wiki/blob/main/selenoid-ui.yml)
http://docker.local:4445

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
### [Webshare-Proxy-IP-Updater](https://github.com/louisa-uno/wiki/blob/main/webshare-proxy-ip-updater.yml)

### [Home Assistant](https://github.com/louisa-uno/wiki/blob/main/homeassistant.yml)
https://home.louisa.uno http://docker.local:8123

### [n8n](https://github.com/louisa-uno/wiki/blob/main/n8n.yml)
https://n8n.louisa.uno

### docker-ripper
http://docker.local:28080
```bash
docker run -d --name="Ripper" -v /mnt/raid1/docker/volumes/docker-ripper-config:/config -v /mnt/raid1/nextcloud/louis/files/Medien/Filme-dvd-ripper:/out:rw -p 28080:9090 --device=/dev/sr0:/dev/sr0 --device=/dev/sg2:/dev/sg0 --privileged rix1337/docker-ripper:manual-latest
```
### cupholder
http://docker.local:3280
```bash
docker run -d --device /dev/cdrom:/dev/cdrom -p 3280:3280 --restart unless-stopped --name cupholder luois45/cupholder
```

### [gitea](https://github.com/louisa-uno/wiki/blob/main/gitea.yml)
https://gitea.louisa.uno http://docker.local:3000

### [whats-up-docker](https://github.com/louisa-uno/wiki/blob/main/whats-up-docker.yml)
http://docker.local:63000

### [cloud - Nextcloud](https://github.com/louisa-uno/wiki/blob/main/nextcloud.yml)
https://cloud.louisa.uno

### [ArchiSteamFarm](https://github.com/louisa-uno/claim-free-steam-packages/blob/main/docker-compose.yml)
https://asf.louisa.uno

### [openspeedtest](https://github.com/louisa-uno/wiki/blob/main/openspeedtest.yml)
https://openspeedtest.louisa.uno

### [ChangeDetection.io](https://github.com/louisa-uno/wiki/blob/main/changedetection.yml)
https://changedetection.louisa.uno

### [Watchtower](https://github.com/louisa-uno/wiki/blob/main/watchtower.yml)

### [Skinbaronbot](https://github.com/louisa-uno/SkinbaronBot_v2/blob/main/docker-compose.yml)

### [VRChat-IP-Grabber](https://github.com/louisa-uno/VRChat-IP-Grabber/blob/main/docker-compose.yml)

### [obsidian (Self-Hosted LiveSync)](https://github.com/louisa-uno/wiki/blob/main/obsidian.yml)
For setup put container in host mode
```bash
export hostname=localhost:5984
export username=louisa
export password=!!!CENSORED!!!
curl -s https://raw.githubusercontent.com/vrtmrz/obsidian-livesync/main/utils/couchdb/couchdb-init.sh | bash
```