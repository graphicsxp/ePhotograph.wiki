    $ ftp dedibackup.dedibox.fr
    $ user: sd-38463
    $ pwd: ****

mysql: use automysqlbackup

backup done using:

    $ backup-manager

scheduled with crontab

src: http://documentation.online.net/fr/serveur-dedie/sauvegarde/sauvegarde-dedibackup

backup mysql db
sudo /bin/bash -c "mysqldump --default-character-set=utf8 -u root -pwelcome1 mydb > dump.sql"