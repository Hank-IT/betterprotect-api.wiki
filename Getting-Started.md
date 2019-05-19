## Supported Operating Systems
We use Betterprotect on Debian Stretch. It should run on any platform supporting the following:

* php7.1 or higher
  * php7.1-curl
  * php7.1-json
  * php7.1-mysql
  * php7.1-opcache
  * php7.1-readline
  * php7.1-gd
  * php7.1-mbstring
  * php7.1-xml
 * MariaDB 10.1 or higher (MySQL should work as well)
 * Apache, Nginx or IIS (with Websocket Proxy support, e.g. proxy_wstunnel)

This guide will assume you are using Debian Stretch. The instructions should be easily transferable to other platforms. If you encounter any problems feel free to open an <a href="https://github.com/MrCrankHank/Betterprotect/issues">issue</a>.

## Install dependencies
Coming soon.

## Download
Coming soon. Have to setup the build process first.

## Extract
Coming soon.

## Create database
Coming soon.

## Setup
**1. Create .env file**
```
cd /var/www/betterprotect
cp .env.example .env
```

**2. Adjust the follow settings to your needs:**
* APP_URL
* DB_HOST
* DB_PORT
* DB_DATABASE
* DB_USERNAME
* DB_PASSWORD
* MAIL_DRIVER
* MAIL_HOST
* MAIL_PORT
* MAIL_USERNAME
* MAIL_PASSWORD
* MAIL_ENCRYPTION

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
apt install supervisor
```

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



 