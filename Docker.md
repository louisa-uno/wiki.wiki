# Documentation
* [Compose file v3](https://docs.docker.com/compose/compose-file/compose-file-v3/)
# Commands
## Images
### See all
```sh
docker ls
```
## Containers
### See all
```sh
docker container ls
```
## Networks
### See all
```sh
docker network ls
```
### IP Lookup
```sh
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name_or_id
```