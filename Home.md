
delete docker
```
apt-get purge docker-ce
```

```
sudo docker ps -a
docker logs discovery
docker inspect discovery
```

tail -f
```
docker logs -f my-container-name
```
recent 10 lines
```
docker logs -n 10 my-container-name
```

check the log
```
docker exec -i -t core /bin/bash
tail -f logs/*
```

```
find / -xdev -type f -size +100M
docker system prune -a -f
sudo docker system prune -a -f --volumes
```