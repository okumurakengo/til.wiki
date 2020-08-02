https://hub.docker.com/_/mysql

```
$ docker container run --name db -e MYSQL_ROOT_PASSWORD=root -d mysql
$ docker container exec -it db mysql -uroot -proot
```

---

my/custom.cnf

```
[mysqld]
general_log=1
log_output=TABLE
```

```
$ docker container run --name db -v /Users/kengookumura/dev/tmp/docker/11_introbook/my:/etc/mysql/conf.d -e MYSQL_ROOT_PASSWORD=root -d mysql
$ docker container exec -it db bash
ls -al /etc/mysql/conf.d
```

```
select argument, CAST( argument AS CHAR( 1000 ) CHARACTER SET utf8) from mysql.general_log order by event_time desc limit 1
```

# Quick reference

# Supported tags and respective Dockerfile links
