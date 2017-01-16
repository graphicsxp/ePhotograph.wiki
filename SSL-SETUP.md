### 'shmcb' session cache not supported

-> ln -s /etc/apache2/mods-available/socache_shmcb.load /etc/apache2/mods-enabled/

### Invalid command 'SSLMutex'

in /etc/apache2/mods-available/ssl.conf 

replace 
SSLMutex  file:${APACHE_RUN_DIR}/ssl_mutex

with
Mutex  file:${APACHE_LOCK_DIR} default

backup database
 mysqldump -u sam -pwelcome1 joliehistoiredev > backup.sql



85
down vote
accepted
sqldump to a text file, find/replace, re-import the sqldump.

Dump the database to a text file
mysqldump -u root -p[root_password] [database_name] > dumpfilename.sql

Restore the database after you have made changes to it.
mysql -u root -p[root_password] [database_name] < dumpfilename.sql



 ## vhost should use port 443

open port 443
sudo ufw allow 443/tcp


## Bouton VOIR MON OFFRE -> change to https

## update wp-config.php

##update robots.txt

## MAXCDN

Update Origin URL in Zone Configuration ! 

Add CNAME cdn to zone2

## enable http2 

add  to vhost 👍 
Protocols h2 http/1.1  

## enable HSTS
add to vhost

Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"

# SSL Forward Secrecy

in ssl.conf do  👍 

SSLProtocol all -SSLv3

SSLHonorCipherOrder on

SSLCipherSuite "ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:RSA+AESGCM:RSA+AES:!aNULL:!MD5:!DSS"


outside <virtualhost>

SSLStaplingCache shmcb:/tmp/stapling_cache(128000)

inside <virtualhost>

SSLUseStapling on


## update OCP URL !!!!!