## Install packages
```
apt install postfix postfix-mysql mariadb-server sudo rsyslog-mysql php7.3-cli php7.3-pdo php7.3-json php7.3-mysql
```

The Betterprotect Policy Service requires PHP.

## Secure MySQL/MariaDB
```
mysql_secure_installation
```

## Create database
```
mysql -u root -p
create database postfix;
create user postfix@localhost identified by 'password';
grant all on postfix.* to postfix@localhost;
flush privileges;
```

## Configure Postfix

This describes the basic postfix setup needed for Betterprotect. This is not a complete configuration. Configure your postfix server to your needs and then insert the marked lines.

```
vi /etc/postfix/main.cf

inet_interfaces = all
compatibility_level=2
mydestination = $myhostname localhost.$mydomain localhost
myhostname = mx00.contoso.com
myorigin = $mydomain

smtpd_helo_required = yes
strict_rfc821_envelopes = yes
disable_vrfy_command = yes

unknown_address_reject_code = 554
unknown_hostname_reject_code = 554
unknown_client_reject_code = 554

# Mail message size 50mb
message_size_limit=52428800

#### TLS Settings ####
tls_preempt_cipherlist = yes
tls_ssl_options = NO_COMPRESSION
tls_high_cipherlist=EDH+CAMELLIA:EDH+aRSA:EECDH+aRSA+AESGCM:EECDH+aRSA+SHA384:EECDH+aRSA+SHA256:EECDH:+CAMELLIA256:+AES256:+CAMELLIA128:+AES128:+SSLv3:!EXPORT:!aNULL:!eNULL:!LOW:!3DES:!MD5:!EXP:!PSK:!DSS:!RC4:!SEED:!ECDSA:CAMELLIA256-SHA:AES256-SHA:CAMELLIA128-SHA:AES128-SHA
tls_random_source = dev:/dev/urandom
tls_random_bytes = 128
tls_daemon_random_bytes = 64

#### Outgoing Connections ####
smtp_use_tls = yes
smtp_tls_security_level=may
smtp_tls_CAfile=/etc/letsencrypt/live/mx00.contoso.com/fullchain.pem
smtp_tls_cert_file=/etc/letsencrypt/live/mx00.contoso.com/cert.pem
smtp_tls_key_file=/etc/letsencrypt/live/mx00.contoso.com/privkey.pem
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
smtp_tls_loglevel = 1
smtp_tls_ciphers = high

#### Incoming Connections ####
smtpd_use_tls = yes
smtpd_tls_security_level = may
smtpd_tls_CAfile = /etc/letsencrypt/live/mx00.contoso.com/fullchain.pem
smtpd_tls_cert_file = /etc/letsencrypt/live/mx00.contoso.com/cert.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mx00.contoso.com/privkey.pem
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtpd_tls_mandatory_protocols = !SSLv2,!SSLv3
smtpd_tls_protocols = !SSLv2,!SSLv3
smtpd_tls_received_header = yes
smtpd_tls_ask_ccert = yes
smtpd_tls_loglevel = 1
smtpd_tls_ciphers = high
smtpd_tls_dh1024_param_file = /etc/ssl/postfix/dhparams.pem

# Used for Betterprotect's Relay Domains feature
relay_domains = mysql:/etc/postfix/mysql-relay-domains.cf

# Used for Betterprotect's Recipient feature
relay_recipient_maps = mysql:/etc/postfix/mysql-relay-recipients.cf

# Common parameters
soft_bounce = no
local_recipient_maps =
local_transport = error:no local delivery
# Used for Betterprotect's Transport map feature
transport_maps = mysql:/etc/postfix/mysql-transport-maps.cf
smtpd_banner = mx00.contoso.com ESMTP
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
delay_warning_time = 4h

mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

smtpd_helo_restrictions =       permit_mynetworks,
                                reject_unauth_destination,
                                reject_non_fqdn_sender,
                                reject_non_fqdn_recipient,
                                reject_unknown_helo_hostname,
                                reject_unknown_recipient_domain,
                                reject_non_fqdn_helo_hostname,
                                reject_invalid_helo_hostname,
                                reject_unauth_pipelining

smtpd_data_restrictions =       reject_unauth_pipelining,
                                reject_multi_recipient_bounce

smtpd_client_restrictions =     permit_mynetworks,
                                reject_unauth_destination,
                                # Used for Betterprotect's Whitelist/Blacklist feature
                                check_policy_service unix:private/betterprotect-policy-server,
                                reject_invalid_hostname,
                                reject_non_fqdn_hostname,
                                reject_unauth_pipelining,
                                reject_unknown_reverse_client_hostname,
                                reject_rbl_client zen.spamhaus.org

smtpd_sender_restrictions =     permit_mynetworks,
                                reject_unauth_destination,
                                reject_non_fqdn_sender,
                                reject_unknown_recipient_domain,
                                reject_unauth_pipelining,
                                reject_unknown_sender_domain

smtpd_recipient_restrictions =  permit_mynetworks,
                                reject_unauth_destination,
                                reject_non_fqdn_sender,
                                reject_unknown_sender_domain,
                                reject_unknown_recipient_domain,
                                reject_unauth_pipelining,
                                reject_non_fqdn_recipient,
                                reject_non_fqdn_helo_hostname,
                                reject_invalid_helo_hostname,
                                reject_non_fqdn_sender,
                                reject_non_fqdn_recipient,
                                reject_unknown_helo_hostname

```
**Betterprotect Policy Server**
```
/etc/postfix/master.cf
betterprotect-policy-server unix -        n       n       -       0       spawn
      user=betterprotect argv=/usr/bin/php -q /opt/betterprotect-policy-server/app.php
```

Used for Betterprotects Whitelist/Blacklist feature.

**relay_recipient_maps = mysql:/etc/postfix/mysql-relay-recipients.cf**
```
user = postfix
password = securePassword
hosts = 127.0.0.1
dbname = postfix
query = select action from relay_recipients where payload = '%s' limit 1
```

Used by Postfix to determine the addresses, for which email is accepted.

**relay_domains = mysql:/etc/postfix/mysql-relay-domains.cf**
```
user = postfix
password = securePassword
hosts = 127.0.0.1
dbname = postfix
query = SELECT domain from relay_domains WHERE domain = '%s' limit 1
```
Used by Postfix to determine the domains for relay.

**transport_maps = mysql:/etc/postfix/mysql-transport-maps.cf**
```
user = postfix
password = securePassword
hosts = 127.0.0.1
dbname = postfix
query = SELECT payload from transport_maps where domain = '%s' limit 1;
```
Used by Postfix to determine the transport for emails.

You can learn more about Postfix configuration here: http://www.postfix.org/postconf.5.html

## Configure logging
Betterprotect requires the mailserver to store all mail logs in a mysql database. The data is then fetched and parsed on user request.

```
vi /etc/rsyslog.d/mysql.conf
$ModLoad ommysql
mail.* :ommysql:localhost,Syslog,username,password

systemctl restart rsyslog
```

## Add user
```
adduser --shell /bin/bash --disabled-password betterprotect
```

## Create Folder
```
mkdir /opt/betterprotect-policy-server
chown -R betterprotect:betterprotect /opt/betterprotect-policy-server
```

Used to store the Betterprotect Policy Server.

## Configure sudo
```
vi /etc/sudoers.d/betterprotect
betterprotect ALL=(ALL) NOPASSWD: /usr/sbin/postqueue,/usr/sbin/postsuper
```

You can continue by adding your server to Betterprotect: https://github.com/MrCrankHank/Betterprotect/wiki/Add-Postfix-to-Betterprotect