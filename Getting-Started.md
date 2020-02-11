## Supported Operating Systems
We use Betterprotect on Debian Buster. It should run on any platform supporting the following:

* php7.3 or higher
  * php7.3-curl
  * php7.3-json
  * php7.3-mysql
  * php7.3-opcache
  * php7.3-readline
  * php7.3-gd
  * php7.3-mbstring
  * php7.3-xml
 * MariaDB 10.1 or higher (MySQL should work as well)
 * Apache, Nginx or IIS (with Websocket Proxy support, e.g. proxy_wstunnel)

This guide will assume you are using Debian Buster. The instructions should be easily transferable to other platforms. If you encounter any problems feel free to open an <a href="https://github.com/MrCrankHank/Betterprotect/issues">issue</a>.

## Install dependencies
```
apt install apache2 libapache2-mod-php7.3 php7.3-curl php7.3-json php7.3-mysql php7.3-opcache php7.3-readline php7.3-gd php7.3-mbstring php7.3-xml mariadb-server supervisor
```

Note: If you are using Debian Stretch you will have to get your php7.1 packages from a third party repository. For example: https://packages.sury.org/php/README.txt

## Secure MySQL/MariaDB
```
mysql_secure_installation
```

## Download

```
cd /var/www
wget https://github.com/MrCrankHank/Betterprotect/releases/download/v.1.3/betterprotect-policy-service-production-8-e441796c7ec3b5bab6d200a28d4318cd62e2f52e.tar.gz
```

Checkout the releases tab on the repository to get the link to the current release. You want the one looking like this: "betterprotect-policy-service-production-8-e441796c7ec3b5bab6d200a28d4318cd62e2f52e.tar.gz". This is a fully build release, including all dependencies. Checkout the build.xml for the necessary steps.

## Extract
```
gunzip betterprotect-policy-service-production-8-e441796c7ec3b5bab6d200a28d4318cd62e2f52e.tar.gz
tar -xvf betterprotect-policy-service-production-8-e441796c7ec3b5bab6d200a28d4318cd62e2f52e.tar
```

## Create database
```
mysql -u root -p
CREATE DATABASE betterprotect;
GRANT ALL PRIVILEGES ON betterprotect.* TO 'betterprotect'@'localhost' IDENTIFIED BY 'your-secret-password-here';
```

## Setup
**1. Create .env file**
```
cd /var/www/betterprotect
cp .env.example .env
vi .env
```

**2. Adjust the follow settings to your needs:**
* APP_URL (Your server URL, optional)
* DB_HOST (Your MySQL/MariaDB host)
* DB_PORT (Your MySQL/MariaDB port)
* DB_DATABASE (Your MySQL/MariaDB database)
* DB_USERNAME (Your MySQL/MariaDB user)
* DB_PASSWORD (Your MySQL/MariaDB user password)
* MAIL_HOST (Your mailserver, optional)
* MAIL_PORT (Your mailserver port, optional)
* MAIL_USERNAME (Your mailserver user, optional)
* MAIL_PASSWORD (Your mailserver user password, optional)
* MAIL_ENCRYPTION (Your mailserver encryption, optional)

**3. Generate secrets**
```
cd /var/www/betterprotect
php artisan key:generate
php artisan jwt:secret
```

## Setup Apache
```
<VirtualHost *:443>
  ServerName betterprotect.contoso.com

  DocumentRoot "/var/www/betterprotect/public"

  <Directory "/var/www/betterprotect/public">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride None
    Require all granted
  </Directory>

  ErrorLog "/var/log/apache2/betterprotect_ssl_error_ssl.log"
  ServerSignature Off
  CustomLog "/var/log/apache2/betterprotect_ssl_access_ssl.log" combined

  SSLEngine on
  SSLCertificateFile      "/etc/ssl/apache2/publicCert.pem"
  SSLCertificateKeyFile   "/etc/ssl/apache2/privateKey.pem"
  SSLCACertificatePath    "/etc/ssl/certs"

  Header append X-FRAME-OPTIONS "DENY"
  Header append Strict-Transport-Security "max-age=31536000"

  <Location "/ws">
    ProxyPass ws://localhost:6001/
    ProxyPassReverse ws://localhost:6001/
  </Location>

  <Directory /var/www/betterprotect/public>
    <IfModule mod_rewrite.c>
      <IfModule mod_negotiation.c>
        Options -MultiViews
      </IfModule>

     RewriteEngine On

     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule ^(.*)/$ / [L,R=301]

     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteRule ^ index.php [L]

     RewriteCond %{HTTP:Authorization} .
     RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
   </IfModule>
  </Directory>
</VirtualHost>
```

## Setup Supervisor
Betterprotect uses a background worker for long running tasks. Supervisor is used to start and monitor the process.

```
vi /etc/supervisor/conf.d/betterprotect-worker.conf
 
[program:betterprotect-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/betterprotect/artisan queue:work --tries 3 --timeout 120 database --queue task
autostart=true
autorestart=true
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/betterprotect/storage/logs/betterprotect-worker.log
```

```
vi /etc/supervisor/conf.d/betterprotect-websocket.conf

[program:betterprotect-websocket]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/betterprotect/artisan websocket:serve
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/betterprotect/storage/logs/betterprotect-websocket.log
```

```
systemctl restart supervisor
```

## Create first user
```
cd /var/www/betterprotect
php artisan user:create
```

## Login using your new user :)

You can continue by configuring your postfix: https://github.com/MrCrankHank/Betterprotect/wiki/Setup-Postfix-Server

 