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

---

Pythonの開発環境を用意しよう！（Mac）
https://prog-8.com/docs/python-env

ERROR: The Python ssl extension was not compiled. Missing the OpenSSL lib? #950
https://github.com/pyenv/pyenv/issues/950

CFLAGS=-I/usr/include/openssl LDFLAGS=-L/usr/lib pyenv install -v 3.8.3

```
  531  CFLAGS=-I/usr/include/openssl LDFLAGS=-L/usr/lib pyenv install -v 3.8.3
  532  pyenv versions
  533  python -V
  534  pyenv global 3.8.3
  535  python -V
  536  source ~/.bash_profile
  537  python -V
```

---

```
docker image pull registry
docker container run -d -p 5000:5000 --name registry registry
docker image tag docker-science localhost:5000/docker-jupyter
docker image push localhost:5000/docker-jupyter
docker image rm localhost:5000/docker-jupyter
docker image rm docker-science
docker image pull localhost:5000/docker-jupyter
```
