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

vhost should use port 443

open port 443
sudo ufw allow 443/tcp
