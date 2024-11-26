# Host
## General
https://192.168.1.187:8006

## ZFS RAID
### How to recreate
Proxmox UI config:
Name: raidz2
Raid Level: RAIDZ2
Compression: on
ashift: 12
```bash
zfs set compression=lz4 raid2
zpool add raid2 log nvme0n1p2
zpool add raid2 cache nvme0n1p1
```

### How to read status & stats
```bash
zpool status
## reading iostats with refresh every 60s
zpool iostat -v raid2 -n 60
```

### How to replace disk
```bash
zpool offline zpool_name disk_name
zpool replace zpool_name old_disk new_disk
## Example:
## zpool offline raid2 ata-ST4000VN006-3CW104_ZW62Y7P7-part1
## zpool replace raid2 /dev/disk/by-id/ata-ST4000VN006-3CW104_ZW62Y7P7-part1 /dev/disk/by-id/ata-ST4000VN008-2DR166_ZDHBJ41W
```

# Docker Host
## General
192.168.1.188 docker.local

## Docker
### Portainer
https://portainer.louisa.uno https://docker.local:9443 https://192.168.1.188:9443
```
docker run -d -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```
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

### [Torrents](https://github.com/louisa-uno/wiki/blob/main/torrents.yml)
- Sonarr: https://sonarr.louisa.uno
- Radarr: https://radarr.louisa.uno
- Jackett: https://jackett.louisa.uno
- qBittorrent: https://qbittorrent.louisa.uno
- Jellyseerr: https://jellyseerr.louisa.uno
- Bazarr: https://bazarr.louisa.uno
- Tdarr: https://tdarr.louisa.uno
- Readarr: https://readarr.louisa.uno
- Jellyfin: https://jellyfin.louisa.uno
- Kavita: https://kavita.louisa.uno

### [n8n](https://github.com/louisa-uno/wiki/blob/main/n8n.yml)
http://docker.local:5678

### docker-ripper
http://docker.local:28080
```
docker run -d --name="Ripper" -v /mnt/raid1/docker/volumes/docker-ripper-config:/config -v /mnt/raid1/nextcloud/louis/files/Medien/Filme-dvd-ripper:/out:rw -p 28080:9090 --device=/dev/sr0:/dev/sr0 --device=/dev/sg2:/dev/sg0 --privileged rix1337/docker-ripper:manual-latest
```
### cupholder
http://docker.local:3280
```
docker run -d --device /dev/cdrom:/dev/cdrom -p 3280:3280 --restart unless-stopped --name cupholder luois45/cupholder
```

### [gitea](https://github.com/louisa-uno/wiki/blob/main/gitea.yml)
https://gitea.louisa.uno http://docker.local:3000

### [whats-up-docker](https://github.com/louisa-uno/wiki/blob/main/whats-up-docker.yml)
http://docker.local:63000

### [cloud - Nextcloud](https://github.com/louisa-uno/wiki/blob/main/nextcloud.yml)
https://cloud.louisa.uno

### [ArchiSteamFarm](https://github.com/louisa-uno/claim-free-steam-packages/blob/main/docker-compose.yml)
http://docker.local:21242

### [openspeedtest](https://github.com/louisa-uno/wiki/blob/main/openspeedtest.yml)
https://openspeedtest.louisa.uno

### [ChangeDetection.io](https://github.com/louisa-uno/wiki/blob/main/changedetection.yml)
https://changedetection.louisa.uno

### [Cloudflared](https://github.com/louisa-uno/wiki/blob/main/cloudflared.yml)

### [Watchtower](https://github.com/louisa-uno/wiki/blob/main/watchtower.yml)