backup : 

`sudo tar cvpfz backup.tgz /  --exclude=/lost+found --exclude=/proc --exclude=/backup.tgz --exclude=/mnt --exclude=/sys --exclude=/var/www/eClient/**/download --exclude=/var/archives --exclude=/var/log --exclude=/backup.tgz --exclude=/boot --exclude=/build --exclude=/dev --exclude=/run --exclude=/lib --exclude=/lib64 --exclude=/lib`


restore:

`tar xvpfz backup.tgz -C /`

add machine name to /etc/hosts

create /var/log folder

`sudo service mysql restart` to create mysqld.sock

start ssh :  `sudo service ssh start`