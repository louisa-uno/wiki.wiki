## General
vps

## Container
### Portainer
https://portainer.louisa.uno https://docker.local:9443 https://192.168.1.188:9443
```bash
docker run -d -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```

### [Cloudflared](https://github.com/louisa-uno/wiki/blob/main/cloudflared.yml)

### [Flame](https://github.com/louisa-uno/wiki/blob/main/flame.yml)
https://flame.louisa.uno

### [Dash.](https://github.com/louisa-uno/wiki/blob/main/dashdot.yml)
https://dashdot.louisa.uno

### [openspeedtest](https://github.com/louisa-uno/wiki/blob/main/vopenspeedtest.yml)
https://openspeedtest.louisa.uno

### [obsidian (Self-Hosted LiveSync)](https://github.com/louisa-uno/wiki/blob/main/vobsidian.yml)
For setup put container in host mode
```bash
export hostname=localhost:5984
export username=louisa
export password=!!!CENSORED!!!
curl -s https://raw.githubusercontent.com/vrtmrz/obsidian-livesync/main/utils/couchdb/couchdb-init.sh | bash
```