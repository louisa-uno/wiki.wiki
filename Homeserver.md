# Portainer
https://portainer.louis45.de http://192.168.178.188:9000
```
docker run -d -p 9000:9000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```
```
docker network create \
--driver overlay \
  portainer_agent_network

docker service create \
  --name portainer_agent \
  --network portainer_agent_network \
  -p 9001:9001/tcp \
  --mode global \
  --constraint 'node.platform.os == linux' \
  --mount type=bind,src=//var/run/docker.sock,dst=/var/run/docker.sock \
  --mount type=bind,src=//var/lib/docker/volumes,dst=/var/lib/docker/volumes \
  portainer/agent:2.16.0
```
# Adguard Home
https://adguard.louis45.de https://192.168.178.188:2443 http://192.168.178.188:280
```yaml
version: '3.7'
services:
  adguardhome:
    image: adguard/adguardhome:latest
    volumes:
      - /opt/AdGuardHome/work:/opt/adguardhome/work
      - /opt/AdGuardHome/conf:/opt/adguardhome/conf
    restart: always
    ports:
      - target: 53
        published: 53
        protocol: tcp
        mode: host
      - target: 53
        published: 53
        protocol: udp
        mode: host
      - 67:67/udp
      - 68:68/udp
      - 280:80/tcp
      - 2443:443/tcp
      - 2443:443/udp
      - 23000:3000/tcp
      - 853:853/tcp
      - 784:784/udp
      - 853:853/udp
      - 8853:8853/udp
      - 5443:5443/tcp
      - 5443:5443/udp
    networks:
      - default
networks:
  default:
    driver: overlay
```
# Bitwarden/Vaultwarden
https://bitwarden.louis45.de http://192.168.178.188:480
```yaml
version: '3.7'
services:
  vaultwarden:
    image: vaultwarden/server:latest
    volumes:
      - /mnt/raid1/docker/volumes/vaultwarden-data:/data/
    restart: always
    ports:
      - 480:80
```
# Flame
https://flame.louis45.de http://192.168.178.188:5005
```yaml
version: '3.7'
services:
  flame:
    image: pawelmalak/flame
    container_name: flame
    volumes:
      - /mnt/raid1/docker/volumes/flame-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - 5005:5005
    environment:
      - PASSWORD=!!!CENSORED!!!
    restart: unless-stopped
```
# Jellyfin
https://jellyfin.louis45.de http://192.168.178.188:8096
```
docker run -d \
--name jellyfin \
-p 8096:8096/tcp \
-p 11900:1900/udp \
-p 7359:7359/udp \
-v /mnt/raid1/docker/volumes/jellyfin-config:/config \
-v /mnt/raid1/docker/volumes/jellyfin-cache:/cache \
--mount type=bind,source=/mnt/raid1/nextcloud/louis/files/Medien,target=/media \
--restart=unless-stopped \
jellyfin/jellyfin
```
# Uptime Kuma
https://uptime-kuma.louis45.de http://192.168.178.188:3001
```yaml
version: '3.7'
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    volumes:
      - /mnt/raid1/docker/volumes/uptime-kuma-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - 3001:3001
    restart: always
```
# [Dash.](https://github.com/MauriceNino/dashdot)
https://dashdot.louis45.de http://192.168.178.188:3301
```yaml
version: '3.7'
services:
  dashdot:
    image: mauricenino/dashdot
    volumes:
      - /:/mnt/host:ro
    ports:
      - 3301:3001
    restart: unless-stopped
    privileged: true
    environment:
      - DASHDOT_SHOW_HOST=true
      - DASHDOT_ENABLE_CPU_TEMPS=true
      - DASHDOT_ENABLE_STORAGE_SPLIT_VIEW=true
      - DASHDOT_USE_IMPERIAL=false
      - DASHDOT_ACCEPT_OOKLA_EULA=true
      - DASHDOT_USE_NETWORK_INTERFACE=enp6s0
      - DASHDOT_FS_VIRTUAL_MOUNTS=/mnt/raid1
```
# VRC-Avatars
https://phpmyadmin.louis45.de http://192.168.178.188:58080
```yaml
version: '3.7'
services:
  db:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: !!!CENSORED!!!
      MYSQL_DATABASE: vrc-avatars
      MYSQL_TCP_PORT: 53306
      MYSQL_UNIX_PORT: 53306
    volumes:
     - /mnt/raid1/docker/volumes/vrc-avatar-db-mysql:/var/lib/mysql
    ports:
      - 53306:53306
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    depends_on:
    - db
    links:
      - db
    environment:
    - PMA_HOST=192.168.178.188
    - PMA_PORT=53306
    - PMA_ARBITRARY= 1
    restart: always
    ports:
      - 58080:80
```
# [Dozzle](https://github.com/amir20/dozzle)
https://dozzle.louis45.de http://192.168.178.188:48080
```yaml
version: '3.7'
services:
  dashdot:
    image: amir20/dozzle
    container_name: dozzle
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - 48080:8080
    restart: unless-stopped
    environment:
      DOZZLE_LEVEL: trace
      DOZZLE_USERNAME: admin
      DOZZLE_PASSWORD: !!!CENSORED!!!
      DOZZLE_NO_ANALYTICS: 1
    healthcheck:
      test: [ "CMD", "/dozzle", "healthcheck" ]
      interval: 3s
      timeout: 30s
      retries: 5
      start_period: 30s
```
# [DiscordShopBot](https://github.com/Luois45/DiscordShopBot)
http://192.168.178.188:13307
```yaml
version: '3.7'
services:
  discordshopbot:
    image: discordshopbot:3.1.1
    depends_on:
      - db
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
        max_attempts: 0
  db:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: !!!CENSORED!!!
      MARIADB_USER: discordshopbot
      MARIADB_PASSWORD: !!!CENSORED!!!
      MYSQL_DATABASE: discordshopbot
      MYSQL_TCP_PORT: 13306
      MYSQL_UNIX_PORT: 13306
    volumes:
      - /mnt/raid1/docker/volumes/discordshopbot-db-mysql:/var/lib/mysql
    ports:
      - 13306:13306
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    depends_on:
      - db
    links:
      - db
    environment:
      - PMA_HOST=192.168.178.188
      - PMA_PORT=13306
      - PMA_ARBITRARY= 1
    restart: always
    ports:
      - 13307:80
```
# [Selenoid UI](https://github.com/aerokube/selenoid-ui)
http://192.168.178.188:4445
```yaml
version: '3.7'
services:
  selenoid:
    image: aerokube/selenoid:latest-release
    network_mode: bridge
    ports:
      - 4444:4444
    volumes:
      - /mnt/raid1/docker/volumes/selenoid-config:/etc/selenoid
      - /var/run/docker.sock:/var/run/docker.sock
  selenoid-ui:
    image: aerokube/selenoid-ui:latest-release
    network_mode: bridge
    links:
      - selenoid
    ports:
      - 4445:8080
    command: ["--selenoid-uri", "http://selenoid:4444"]
```
/mnt/raid1/docker/volumes/selenoid-config/browsers.json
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
# [Webshare-Proxy-IP-Updater](https://github.com/Luois45/Webshare-Proxy-IP-Updater)
```yaml
version: '3.7'
services:
  app:
    image: luois45/webshare-proxy_ip-updater:latest
    environment:
      - APIKEY=!!!CENSORED!!!
      - DELAY=30
    restart: always
```
# ESPHome
http://192.168.178.188:6052
```yaml
version: '3.7'
services:
  esphome:
    container_name: esphome
    image: esphome/esphome
    volumes:
      - /mnt/raid1/docker/volumes/esphome-config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: always
    privileged: true
    environment:
      - ESPHOME_DASHBOARD_USE_PING=true
    ports:
      - 6052:6052/tcp
      - 5353:5353/udp
```
# Home Assistant
http://192.168.178.188:8123
```yaml
version: '3.7'
services:
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - /mnt/raid1/docker/volumes/homeassistant-config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
    privileged: true
    ports:
      - 8123:8123
```
# [nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager)
https://nginx-proxy-manager.louis45.de http://192.168.178.188:81
```yaml
version: '3.7'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - /mnt/raid1/docker/volumes/nginx-proxy-manager-data:/data
      - /mnt/raid1/docker/volumes/nginx-proxy-manager-letsencrypt:/etc/letsencrypt
```
# Torrents
- Sonarr: http://192.168.178.188:8989
- Radarr: http://192.168.178.188:7878
- Jackett: http://192.168.178.188:9117
- qBittorrent: http://192.168.178.188:8080
- Jellyseerr: https://jellyseerr.louis45.de
```yaml
version: "3.7"
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    user: 0:0
    depends_on:
      - jackett
      - qbittorrent
    environment:
      - PUID=0
      - PGID=0
      - TZ=Europe/Berlin
    volumes:
      - /mnt/raid1/docker/volumes/sonarr-config:/config
      - /mnt/raid1/nextcloud/louis/files/Medien:/tv
      - /mnt/raid1/nextcloud/louis/files/Downloads:/downloads
    ports:
      - 8989:8989
    restart: unless-stopped
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    user: 0:0
    depends_on:
      - jackett
      - qbittorrent
    environment:
      - PUID=0
      - PGID=0
      - TZ=Europe/Berlin
    volumes:
      - /mnt/raid1/docker/volumes/radarr-config:/config
      - /mnt/raid1/nextcloud/louis/files/Medien:/movies
      - /mnt/raid1/nextcloud/louis/files/Downloads:/downloads
    ports:
      - 7878:7878
    restart: unless-stopped
  jackett:
    image: lscr.io/linuxserver/jackett:latest
    container_name: jackett
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Berlin
      - AUTO_UPDATE=true
    volumes:
      - /mnt/raid1/docker/volumes/jackett-config:/config
      - /mnt/raid1/docker/volumes/jackett-downloads:/downloads
    ports:
      - 9117:9117
    restart: unless-stopped
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Berlin
      - WEBUI_PORT=8080
    volumes:
      - /mnt/raid1/docker/volumes/qbittorrent-config:/config
      - /mnt/raid1/nextcloud/louis/files/Downloads:/downloads
    ports:
      - 8080:8080
      - 6881:6881
      - 6881:6881/udp
    restart: unless-stopped
  jellyseerr:
    image: fallenbagel/jellyseerr:latest
    container_name: jellyseerr
    depends_on:
      - sonarr
      - radarr
    environment:
      - LOG_LEVEL=debug
      - TZ=Europe/Berlin
    ports:
      - 5055:5055
    volumes:
      - /mnt/raid1/docker/volumes/jellyseerr-config:/app/config
    restart: unless-stopped
```