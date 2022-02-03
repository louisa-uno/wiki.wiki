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
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' name_of_container
```