Installation with Docker:
```
docker run -it -v C:/PATH_Programs/ArchiSteamFarm/config:/app/config -p 127.0.0.1:21242:1242 -p [::1]:21242:1242 --name ArchiSteamFarm justarchi/archisteamfarm
```
Dashboard: http://127.0.0.1:21242/bots