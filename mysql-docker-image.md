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

---

# Quick reference

# Supported tags and respective Dockerfile links

# Environment Variables

## `MYSQL_ROOT_PASSWORD`

この変数は必須であり、MySQLルートスーパーユーザーアカウントに設定されるパスワードを指定

## `MYSQL_DATABASE`

この変数はオプションで、イメージの起動時に作成するデータベースの名前を指定することができます。
ユーザ/パスワードが指定されている場合 (下記参照)、そのユーザはこのデータベースへのスーパーユーザアクセス (GRANT ALLに対応) を許可されます。

## `MYSQL_USER`, `MYSQL_PASSWORD`

これらの変数はオプションで、新しいユーザーを作成したり、そのユーザーのパスワードを設定したりするために使用されます。
このユーザーには、MYSQL_DATABASE 変数で指定されたデータベースのスーパーユーザー権限（上記参照）が付与されます。
ユーザーを作成するには、両方の変数が必要です。

ルート・スーパーユーザーを作成するためにこのメカニズムを使用する必要はないことに注意してください。

## `MYSQL_ALLOW_EMPTY_PASSWORD`

これはオプションの変数です。
yes のような空でない値を設定すると、root ユーザの空白のパスワードでコンテナを起動することができます。
注意: この変数を yes に設定すると、MySQL インスタンスが完全に保護されなくなり、誰でも完全なスーパーユーザアクセスが可能になるため、本当に何をしているのかわからない場合以外は、この変数を yes に設定することは推奨されません。

// todo MYSQL_ROOT_PASSWORD は必須だけど、併用したらどっちになる？

## `MYSQL_RANDOM_ROOT_PASSWORD`

これはオプションの変数です。yes のような空でない値を設定すると、ルートユーザのためのランダムな初期パスワードを生成します (pwgen を使用して)。生成されたルートパスワードは標準出力に出力されます (GENERATED ROOT PASSWORD: ....)。

// todo MYSQL_ROOT_PASSWORD は必須だけど、併用したらどっちになる？

## `MYSQL_ONETIME_PASSWORD`

ルート（MYSQL_USERで指定されたユーザーではありません！）ユーザーをinitが完了した時点で期限切れになるように設定し、初回ログイン時にパスワードの変更を強制します。
空でない値を指定すると、この設定が有効になります。注: この機能は MySQL 5.6+ でのみサポートされています。
MySQL 5.5でこのオプションを使用すると、初期化時に適切なエラーがスローされます。

// todo

## `MYSQL_INITDB_SKIP_TZINFO`

# Docker Secrets

環境変数を介して機密情報を渡す代わりに、_FILEを前にリストされた環境変数に追加して、初期化スクリプトがコンテナ内に存在するファイルからそれらの変数の値をロードするようにすることができます。
特に、/run/secrets/<secret_name>ファイルに保存されているDockerの秘密ファイルからパスワードをロードするために使用することができます。
例えば、以下のようになります。

```
$ docker run --name some-mysql -e MYSQL_ROOT_PASSWORD_FILE=/run/secrets/mysql-root -d mysql:tag
```

動作未確認

# Initializing a fresh instance

```
$ docker container run --name db -v $PWD/sql:/docker-entrypoint-initdb.d -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=sample -d mysql
c380839e9528e967c33221fc6063c14d839c31db4bbf677da36bd943b5029714
$ docker exec db mysql -uroot -proot -Dsample -e'select * from a'
mysql: [Warning] Using a password on the command line interface can be insecure.
num
1
2
5
7
10
11
21
```

sql/init.sql

```
create table a (num int);
insert into a values(1),(2),(5),(7),(10),(11),(21);
```

# Caveats

## Where to Store Data

```
docker container run --name db -v $PWD/db:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=sample -d mysql
```




---

# 4.9 Environment Variables

https://dev.mysql.com/doc/refman/5.7/en/environment-variables.html

