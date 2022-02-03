Installation with Docker:
```
docker run --name adguardhome --restart unless-stopped -v C:/PATH_Programs/AdGuardHome/work:/opt/adguardhome/work -v C:/PATH_Programs/AdGuardHome/conf:/opt/adguardhome/conf -p 53:53/tcp -p 53:53/udp -p 67:67/udp -p 68:68/udp -p 280:80/tcp -p 2443:443/tcp -p 443:443/udp -p 23000:3000/tcp -p 853:853/tcp -p 784:784/udp -p 853:853/udp -p 8853:8853/udp -p 5443:5443/tcp -p 5443:5443/udp -d adguard/adguardhome
```
Dashboard: http://docker.local:280/