- [Ubuntuのバージョン確認 - Qiita](https://qiita.com/glires/items/a2a07565207509af0e83)
- [vagrantを使用したlaravelの環境構築](https://taroosg.io/laravel-in-vagrant)
- [How To Install PHP 7.4 on Ubuntu 20.04/18.04/16.04](https://computingforgeeks.com/how-to-install-php-on-ubuntu/)
- [nginx の最新版を Ubuntu 18.04 に apt インストールする](https://xn--o9j8h1c9hb5756dt0ua226amc1a.com/?p=3100)
- [Ubuntu 18.04にNginx、PHP 7.4、MySQL 5.7をインストールする - Qiita](https://qiita.com/kshiva1126/items/676d939584e0506bb501)
- [Install MySQL 8 on Ubuntu 20.04 LTS](https://www.techiediaries.com/ubuntu/install-mysql-8-ubuntu-20-04/)


```console
$ vagrant box add bento/ubuntu-20.04
==> box: Loading metadata for box 'bento/ubuntu-20.04'
    box: URL: https://vagrantcloud.com/bento/ubuntu-20.04
This box can work with multiple providers! The providers that it
can work with are listed below. Please review the list and choose
the provider you will be working with.

1) hyperv
2) parallels
3) virtualbox
4) vmware_desktop

Enter your choice: 3
==> box: Adding box 'bento/ubuntu-20.04' (v202005.21.0) for provider: virtualbox
    box: Downloading: https://vagrantcloud.com/bento/boxes/ubuntu-20.04/versions/202005.21.0/providers/virtualbox.box
Download redirected to host: vagrantcloud-files-production.s3.amazonaws.com
==> box: Successfully added box 'bento/ubuntu-20.04' (v202005.21.0) for 'virtualbox'!

$ vagrant box list
bento/ubuntu-20.04 (virtualbox, 202005.21.0)

$ vagrant init bento/ubuntu-20.04
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.

$ vi Vagrantfile 
```

```diff
-  # config.vm.network "private_network", ip: "192.168.33.10"
+  config.vm.network "private_network", ip: "192.168.33.10"
```

```console
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Importing base box 'bento/ubuntu-20.04'...
==> default: Matching MAC address for NAT networking...
==> default: Checking if box 'bento/ubuntu-20.04' version '202005.21.0' is up to date...
==> default: Setting the name of the VM: 05_symfony_default_1594573012882_23475
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
    default: Adapter 2: hostonly
==> default: Forwarding ports...
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
    default: 
    default: Vagrant insecure key detected. Vagrant will automatically replace
    default: this with a newly generated keypair for better security.
    default: 
    default: Inserting generated public key within guest...
    default: Removing insecure key from the guest if it's present...
    default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
    default: The guest additions on this VM do not match the installed version of
    default: VirtualBox! In most cases this is fine, but in rare cases it can
    default: prevent things such as shared folders from working properly. If you see
    default: shared folder errors, please make sure the guest additions within the
    default: virtual machine match the version of VirtualBox you have installed on
    default: your host and reload your VM.
    default: 
    default: Guest Additions Version: 6.1.8
    default: VirtualBox Version: 6.0
==> default: Configuring and enabling network interfaces...
==> default: Mounting shared folders...
    default: /vagrant => /Users/kengookumura/dev/tmp/vagrant/05_symfony

$ vagrant status
Current machine states:

default                   running (virtualbox)

The VM is running. To stop this VM, you can run `vagrant halt` to
shut it down forcefully, or you can run `vagrant suspend` to simply
suspend the virtual machine. In either case, to restart it again,
simply run `vagrant up`.

$ vagrant ssh
Welcome to Ubuntu 20.04 LTS (GNU/Linux 5.4.0-31-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Sun 12 Jul 2020 04:59:47 PM UTC

  System load:  0.13              Processes:             107
  Usage of /:   2.5% of 61.31GB   Users logged in:       0
  Memory usage: 14%               IPv4 address for eth0: 10.0.2.15
  Swap usage:   0%                IPv4 address for eth1: 192.168.33.10


0 updates can be installed immediately.
0 of these updates are security updates.


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

vagrant@vagrant:~$ sudo ufw disable
Firewall stopped and disabled on system startup

vagrant@vagrant:~$ sudo apt-get update
Hit:1 http://archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://security.ubuntu.com/ubuntu focal-security InRelease [107 kB]
Get:3 http://archive.ubuntu.com/ubuntu focal-updates InRelease [107 kB]
Get:4 http://security.ubuntu.com/ubuntu focal-security/main amd64 Packages [129 kB]
Get:5 http://archive.ubuntu.com/ubuntu focal-backports InRelease [98.3 kB]
Get:6 http://security.ubuntu.com/ubuntu focal-security/main i386 Packages [46.2 kB]
Get:7 http://security.ubuntu.com/ubuntu focal-security/main Translation-en [46.8 kB]
Get:8 http://security.ubuntu.com/ubuntu focal-security/restricted i386 Packages [6,356 B]
Get:9 http://security.ubuntu.com/ubuntu focal-security/restricted amd64 Packages [25.3 kB]
Get:10 http://security.ubuntu.com/ubuntu focal-security/restricted Translation-en [6,812 B]
Get:11 http://security.ubuntu.com/ubuntu focal-security/universe amd64 Packages [37.2 kB]     
Get:12 http://security.ubuntu.com/ubuntu focal-security/universe i386 Packages [13.0 kB]      
Get:13 http://security.ubuntu.com/ubuntu focal-security/universe Translation-en [19.6 kB]
Get:14 http://security.ubuntu.com/ubuntu focal-security/multiverse amd64 Packages [1,172 B]    
Get:15 http://archive.ubuntu.com/ubuntu focal-updates/main i386 Packages [125 kB]        
Get:16 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages [240 kB]
Get:17 http://archive.ubuntu.com/ubuntu focal-updates/main Translation-en [95.2 kB]
Get:18 http://archive.ubuntu.com/ubuntu focal-updates/restricted i386 Packages [6,356 B]
Get:19 http://archive.ubuntu.com/ubuntu focal-updates/restricted amd64 Packages [25.3 kB]
Get:20 http://archive.ubuntu.com/ubuntu focal-updates/restricted Translation-en [6,812 B]
Get:21 http://archive.ubuntu.com/ubuntu focal-updates/universe amd64 Packages [126 kB]
Get:22 http://archive.ubuntu.com/ubuntu focal-updates/universe i386 Packages [67.1 kB]
Get:23 http://archive.ubuntu.com/ubuntu focal-updates/universe Translation-en [63.3 kB]
Get:24 http://archive.ubuntu.com/ubuntu focal-updates/multiverse amd64 Packages [1,172 B]
Get:25 http://archive.ubuntu.com/ubuntu focal-backports/universe amd64 Packages [2,788 B]
Get:26 http://archive.ubuntu.com/ubuntu focal-backports/universe i386 Packages [1,956 B]
Get:27 http://archive.ubuntu.com/ubuntu focal-backports/universe Translation-en [1,272 B]
Fetched 1,406 kB in 3s (506 kB/s) 
Reading package lists... Done

vagrant@vagrant:~$ sudo apt install -y nginx

vagrant@vagrant:~$ nginx -v
nginx version: nginx/1.18.0 (Ubuntu)

vagrant@vagrant:~$ sudo systemctl enable nginx
Synchronizing state of nginx.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable nginx

vagrant@vagrant:~$ sudo systemctl start nginx
vagrant@vagrant:~$ systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2020-07-12 17:13:17 UTC; 1min 27s ago
       Docs: man:nginx(8)
   Main PID: 13900 (nginx)
      Tasks: 2 (limit: 1074)
     Memory: 4.5M
     CGroup: /system.slice/nginx.service
             ├─13900 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
             └─13901 nginx: worker process

Jul 12 17:13:17 vagrant systemd[1]: Starting A high performance web server and a reverse proxy server...
Jul 12 17:13:17 vagrant systemd[1]: Started A high performance web server and a reverse proxy server.

vagrant@vagrant:~$ sudo apt install php php-cli php-fpm php-json php-pdo php-mysql php-zip php-gd  php-mbstring php-curl php-xml php-pear php-bcmath

vagrant@vagrant:~$ php --version
PHP 7.4.3 (cli) (built: May 26 2020 12:24:22) ( NTS )
Copyright (c) The PHP Group
Zend Engine v3.4.0, Copyright (c) Zend Technologies
    with Zend OPcache v7.4.3, Copyright (c), by Zend Technologies

vagrant@vagrant:~$ systemctl status php7.4-fpm nginx
● php7.4-fpm.service - The PHP 7.4 FastCGI Process Manager
     Loaded: loaded (/lib/systemd/system/php7.4-fpm.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2020-07-12 17:21:31 UTC; 25min ago
       Docs: man:php-fpm7.4(8)
    Process: 16921 ExecStartPost=/usr/lib/php/php-fpm-socket-helper install /run/php/php-fpm.sock /etc/php/7.4/fpm/pool.d/>
   Main PID: 16908 (php-fpm7.4)
     Status: "Processes active: 0, idle: 2, Requests: 0, slow: 0, Traffic: 0req/sec"
      Tasks: 3 (limit: 1074)
     Memory: 9.3M
     CGroup: /system.slice/php7.4-fpm.service
             ├─16908 php-fpm: master process (/etc/php/7.4/fpm/php-fpm.conf)
             ├─16919 php-fpm: pool www
             └─16920 php-fpm: pool www

Jul 12 17:21:31 vagrant systemd[1]: Starting The PHP 7.4 FastCGI Process Manager...
Jul 12 17:21:31 vagrant systemd[1]: Started The PHP 7.4 FastCGI Process Manager.

● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2020-07-12 17:16:00 UTC; 31min ago
       Docs: man:nginx(8)
   Main PID: 728 (nginx)
      Tasks: 2 (limit: 1074)
     Memory: 13.5M
     CGroup: /system.slice/nginx.service
             ├─728 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
             └─729 nginx: worker process

Jul 12 17:16:00 vagrant systemd[1]: Starting A high performance web server and a reverse proxy server...
Jul 12 17:16:00 vagrant systemd[1]: Started A high performance web server and a reverse proxy server.
```

```console
vagrant@vagrant:~$ sudo vim /etc/nginx/fastcgi_params

fastcgi_param  QUERY_STRING       $query_string;
fastcgi_param  REQUEST_METHOD     $request_method;
fastcgi_param  CONTENT_TYPE       $content_type;
fastcgi_param  CONTENT_LENGTH     $content_length;

fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  REQUEST_URI        $request_uri;
fastcgi_param  DOCUMENT_URI       $document_uri;
fastcgi_param  DOCUMENT_ROOT      $document_root;
fastcgi_param  SERVER_PROTOCOL    $server_protocol;
fastcgi_param  REQUEST_SCHEME     $scheme;
fastcgi_param  HTTPS              $https if_not_empty;
fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;

fastcgi_param  GATEWAY_INTERFACE  CGI/1.1;
fastcgi_param  SERVER_SOFTWARE    nginx/$nginx_version;

fastcgi_param  REMOTE_ADDR        $remote_addr;
fastcgi_param  REMOTE_PORT        $remote_port;
fastcgi_param  SERVER_ADDR        $server_addr;
fastcgi_param  SERVER_PORT        $server_port;
fastcgi_param  SERVER_NAME        $server_name;

# PHP only, required if PHP was built with --enable-force-cgi-redirect
fastcgi_param  REDIRECT_STATUS    200;

vagrant@vagrant:~$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
vagrant@vagrant:~$ sudo service nginx restart

vagrant@vagrant:~$ sudo vim /etc/nginx/sites-available/default 
```

```diff
-        index index.html index.htm index.nginx-debian.html;
+        index index.php index.html index.htm index.nginx-debian.html;
```

```diff
-        #location ~ \.php$ {
-        #       include snippets/fastcgi-php.conf;
-        #
-        #       # With php-fpm (or other unix sockets):
-        #       fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
-        #       # With php-cgi (or other tcp sockets):
-        #       fastcgi_pass 127.0.0.1:9000;
-        #}
+        location ~ \.php$ {
+                include snippets/fastcgi-php.conf;
+
+                # With php-fpm (or other unix sockets):
+                fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
+                # With php-cgi (or other tcp sockets):
+                # fastcgi_pass 127.0.0.1:9000;
+                include fastcgi_params;
+        }
```

```console
vagrant@vagrant:~$ sudo service nginx restart

vagrant@vagrant:~$ sudo sh -c "echo '<?php phpinfo();' > /var/www/html/index.php"

vagrant@vagrant:~$ sudo apt install mysql-server

vagrant@vagrant:~$ sudo mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.20-0ubuntu0.20.04.1 (Ubuntu)

Copyright (c) 2000, 2020, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
Query OK, 0 rows affected (0.01 sec)

mysql> create database sample character set utf8mb4 collate utf8mb4_general_ci;
Query OK, 1 row affected (0.00 sec)

mysql> show schemas;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sample             |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

mysql> quit
Bye
vagrant@vagrant:~$ 

vagrant@vagrant:~$ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
vagrant@vagrant:~$ php -r "if (hash_file('sha384', 'composer-setup.php') === 'e5325b19b381bfd88ce90a5ddb7823406b2a38cff6bb704b0acc289a09c8128d4a8ce2bbafcd1fcbdc38666422fe2806') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
Installer verified
vagrant@vagrant:~$ php composer-setup.php
All settings correct for using Composer
Downloading...

Composer (version 1.10.8) successfully installed to: /home/vagrant/composer.phar
Use it: php composer.phar

vagrant@vagrant:~$ php -r "unlink('composer-setup.php');"
vagrant@vagrant:~$ 
vagrant@vagrant:~$ sudo mv composer.phar /usr/local/bin/composer
vagrant@vagrant:~$ composer -V
Composer version 1.10.8 2020-06-24 21:23:30


vagrant@vagrant:~$ cd /var/www/html/
vagrant@vagrant:/var/www/html$ 

vagrant@vagrant:/var/www/html$ sudo chmod 777 . #開発環境なので雑に
vagrant@vagrant:/var/www/html$ composer create-project symfony/website-skeleton symfony #symfonyというフォルダでプロジェクト作成
vagrant@vagrant:/var/www/html$ composer create-project symfony/website-skeleton:^5.1 symfony #バージョン指定する場合
vagrant@vagrant:/var/www/html$ cd symfony/
```

http://192.168.33.10/symfony/public/

```console
vagrant@vagrant:/var/www/html$ sudo vim /etc/nginx/sites-available/default 
```

```diff
-        root /var/www/html;
+        root /var/www/html/symfony/public;
```

```diff
         location / {
                 # First attempt to serve request as file, then
                 # as directory, then fall back to displaying a 404.
-                try_files $uri $uri/ =404;
+                # try_files $uri $uri/ =404;
+                try_files $uri $uri/ /index.php;
         }
```

```console
vagrant@vagrant:/var/www/html$ sudo service nginx restart
```

```console
vagrant@vagrant:/var/www/html/symfony$ php bin/console make:controller ProductController #コントローラ作成
```

```php:src/Controller/ProductController.php
<?php

namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Routing\Annotation\Route;

class ProductController extends AbstractController
{
    /**
     * @Route("/product", name="product")
     */
    public function index()
    {
        return $this->render('product/index.html.twig', [
            'controller_name' => 'ProductController',
        ]);
    }
}
```

http://192.168.33.10/product

```diff:.env
- DATABASE_URL=mysql://db_user:db_password@127.0.0.1:3306/db_name?serverVersion=5.7
+ DATABASE_URL=mysql://root:root@127.0.0.1:3306/sample?serverVersion=8.0
```

```console
vagrant@vagrant:/var/www/html/symfony$ php bin/console make:entity

 Class name of the entity to create or update (e.g. FierceKangaroo):
 > Product

 created: src/Entity/Product.php
 created: src/Repository/ProductRepository.php
 
 Entity generated! Now let's add some fields!
 You can always add more fields later manually or by re-running this command.

 New property name (press <return> to stop adding fields):
 > name

 Field type (enter ? to see all types) [string]:
 > string

 Field length [255]:
 > 255

 Can this field be null in the database (nullable) (yes/no) [no]:
 > no

 updated: src/Entity/Product.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > price

 Field type (enter ? to see all types) [string]:
 > integer

 Can this field be null in the database (nullable) (yes/no) [no]:
 > no

 updated: src/Entity/Product.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > 


           
  Success! 
           

 Next: When you're ready, create a migration with php bin/console make:migration
```

```php:src/Entity/Product.php
<?php

namespace App\Entity;

use App\Repository\ProductRepository;
use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity(repositoryClass=ProductRepository::class)
 */
class Product
{
    /**
     * @ORM\Id()
     * @ORM\GeneratedValue()
     * @ORM\Column(type="integer")
     */
    private $id;

    /**
     * @ORM\Column(type="string", length=255)
     */
    private $name;

    /**
     * @ORM\Column(type="integer")
     */
    private $price;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getName(): ?string
    {
        return $this->name;
    }

    public function setName(string $name): self
    {
        $this->name = $name;

        return $this;
    }

    public function getPrice(): ?int
    {
        return $this->price;
    }

    public function setPrice(int $price): self
    {
        $this->price = $price;

        return $this;
    }
}
```

```php:src/Repository/ProductRepository.php
<?php

namespace App\Repository;

use App\Entity\Product;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

/**
 * @method Product|null find($id, $lockMode = null, $lockVersion = null)
 * @method Product|null findOneBy(array $criteria, array $orderBy = null)
 * @method Product[]    findAll()
 * @method Product[]    findBy(array $criteria, array $orderBy = null, $limit = null, $offset = null)
 */
class ProductRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, Product::class);
    }

    // /**
    //  * @return Product[] Returns an array of Product objects
    //  */
    /*
    public function findByExampleField($value)
    {
        return $this->createQueryBuilder('p')
            ->andWhere('p.exampleField = :val')
            ->setParameter('val', $value)
            ->orderBy('p.id', 'ASC')
            ->setMaxResults(10)
            ->getQuery()
            ->getResult()
        ;
    }
    */

    /*
    public function findOneBySomeField($value): ?Product
    {
        return $this->createQueryBuilder('p')
            ->andWhere('p.exampleField = :val')
            ->setParameter('val', $value)
            ->getQuery()
            ->getOneOrNullResult()
        ;
    }
    */
}
```

```console
vagrant@vagrant:/var/www/html/symfony$ php bin/console make:migration

           
  Success! 
           

 Next: Review the new migration "src/Migrations/Version20200712195006.php"
 Then: Run the migration with php bin/console doctrine:migrations:migrate
 See https://symfony.com/doc/current/bundles/DoctrineMigrationsBundle/index.html



vagrant@vagrant:/var/www/html/symfony$ php bin/console doctrine:migrations:migrate
                                                              
                    Application Migrations                    
                                                              

WARNING! You are about to execute a database migration that could result in schema changes and data loss. Are you sure you wish to continue? (y/n)y
Migrating up to 20200712195006 from 0

  ++ migrating 20200712195006

     -> CREATE TABLE product (id INT AUTO_INCREMENT NOT NULL, name VARCHAR(255) NOT NULL, price INT NOT NULL, PRIMARY KEY(id)) DEFAULT CHARACTER SET utf8mb4 COLLATE `utf8mb4_unicode_ci` ENGINE = InnoDB

  ++ migrated (took 52.8ms, used 18M memory)

  ------------------------

  ++ finished in 57ms
  ++ used 18M memory
  ++ 1 migrations executed
  ++ 1 sql queries



vagrant@vagrant:/var/www/html/symfony$ mysql -uroot -proot sample -e 'show tables;'
mysql: [Warning] Using a password on the command line interface can be insecure.
+--------------------+
| Tables_in_sample   |
+--------------------+
| migration_versions |
| product            |
+--------------------+
```

```diff
  namespace App\Controller;

+ use App\Entity\Product;
  use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
  use Symfony\Component\Routing\Annotation\Route;

  class ProductController extends AbstractController
  {
    /**
     * @Route("/product", name="product")
     */
     public function index()
     {
+        // 保存
+        $entityManager = $this->getDoctrine()->getManager();
+        $product = new Product();
+        $product->setName('Keyboard');
+        $product->setPrice(1999);
+        $entityManager->persist($product);
+        $entityManager->flush();
+
+        // 取得
+        $id = 1;
+        $product = $this->getDoctrine()
+            ->getRepository(Product::class)
+            ->find($id);
+        if (!$product) {
+            throw $this->createNotFoundException(
+                'No product found for id '.$id
+            );
+        }
+        dd($product);

         return $this->render('product/index.html.twig', [
             'controller_name' => 'ProductController',
         ]);
     }
```
