```
docker search registry
docker image pull registry
docker images
docker container run -d -p 5000:5000 --name registry registry
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
7ce44d1ccf6d        registry            "/entrypoint.sh /etc…"   13 seconds ago      Up 12 seconds       0.0.0.0:5000->5000/tcp   registry
```