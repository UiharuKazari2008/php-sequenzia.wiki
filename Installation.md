# Ubuntu Installation Guide

These steps will install Sequenzia and all programs needed on a fresh install of Ubuntu 14.04 LTS. This is a rather quick guide for local use. 

NOTE: There will be a Ansible playbook to speedup this process 

Programs that will be installed are:

* Ubuntu 18.04 (For now, Will be moved to BSD)
* PHP 7.2
* MySQL 5.7
* NGINX
* Git
* Composer
* Unzip

---

Most commands need root privileges, so use root user:

    sudo su

Update packages:

    apt-get update

Install packages and PHP extensions. MySQL will ask for root password, so enter the password you want:

    apt-get install -y php7.2-fpm php7.2-xml nginx git imagemagick mysql-server-5.7 php7.2-imagick php7.2-mysql unzip ffmpeg

Install Composer (extracted from its [download page](https://getcomposer.org/download/)):

```bash
curl -sS https://getcomposer.org/installer -o composer-setup.php
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

Configure MySQL, Put whatever password for Root because it won't matter (see later in the guide)

    mysql_secure_installation 


Configure NGINX. Open the default configuration file:

    nano /etc/nginx/sites-available/default

And paste this either at the bottom or top of the file. Make sure to change `/path/to/sequenzia/public` to the correct path:

```nginx
server {
        listen 3000 default_server;

        root /home/sequenzia/sequenzia/public;

        rewrite "^/(?:data/)?(preview|sample|jpeg|image)/([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{28})(?:/.*?)?(\.[\w]+)$" /data/$1/$2/$3/$2$3$4$5 last;

        location / {
                try_files $uri /index.php$is_args$query_string;
        }

        location ~ \.php$ {
                include fastcgi.conf;
                fastcgi_pass unix:/run/php/php7.2-fpm.sock;
        }
}
```

By default the maximum file size allowed is only about 2MB. To increase that limit (for example to 50MB) you have to configure both NGINX and PHP, so open `/etc/nginx/nginx.conf` and add this inside the `http` block:

```nginx
http {
    # ...etc

    client_max_body_size 600M;
}
```

Now to configure PHP, open `/etc/php/7.0/fpm/php.ini` and search for:

* `post_max_size` (around line 656) and set it to `550M`
* `upload_max_filesize` (around line 798) and set it `500M`
* Let's also turn on error display, which will help to debug things if anything goes wrong, so search for `display_errors` (around line 462) and set it to `On`.

Change SQL Servers Record Mode (This is temporary until all SQL statements have been updated, I don know if there will be a migration plan yet. Sorry)

```
nano /etc/mysql/my.cnf
```

```
[mysqld]
sql_mode        = NO_ENGINE_SUBSTITUTION
```

Create a database for Sequenzia: (and set your root password)

    mysql -u root
    CREATE DATABASE sequenzia COLLATE utf8_general_ci;
    ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourNewRootPassword';
    exit

Create a user account for the database and grant all, don't know that statement I use MySQL Workbench

Exit root user:

    exit

Clone Sequenzia repository, then go into the folder:

    git clone https://code.acr.moe/kazari/sequenzia/ --depth 1
    cd sequenzia

Install dependencies:

    composer install

Make a copy of the Sequenzia config files:

    cp config/config.php.example config/config.php
    cp config/database.yml.example config/database.yml

Set your database username (root) and the password you chose in `config/database.yml`. If you're accessing the site from a different computer/device, open `config/config.php` and set `$server_host` and `$url_base` accordingly (to check for your local IP run `ifconfig`).

Run the Sequenzia Init Setup:

    php install.php

Set permissions to folders. Note that this is **NOT** the correct way to do this, but for a local installation it doesn't matter:

    chmod -R 0777 log tmp
    sudo chown -R www-data:www-data public/data/

Reload both NGINX and PHP so changes take effect:

```
sudo service nginx reload
sudo service php7.2-fpm reload
```

Go to `http://yourip:3000`. Your site should be working!
