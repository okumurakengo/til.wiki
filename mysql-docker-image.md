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

---

デフォルトcharset、動作は未確認

```
$ docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:tag --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

# Quick reference

# Supported tags and respective Dockerfile links


---

# 4.9 Environment Variables

https://dev.mysql.com/doc/refman/5.7/en/environment-variables.html

