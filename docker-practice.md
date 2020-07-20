```
docker search registry
docker image pull registry
docker images
docker container run -d -p 5000:5000 --name registry registry
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
7ce44d1ccf6d        registry            "/entrypoint.sh /etc…"   13 seconds ago      Up 12 seconds       0.0.0.0:5000->5000/tcp   registry
```

https://github.com/asashiho/dockertext2/tree/master/chap06

```
build -t docker-science .
docker images
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
<none>                  <none>              1696aafa3cda        4 minutes ago       713MB
jupyter/base-notebook   latest              93de0751577c        7 days ago          713MB
registry                latest              2d4f4b5309b1        4 weeks ago         26.2MB
```
