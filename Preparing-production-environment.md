### get repo

    sam@sd-38463:/var/www/ePhotograph/app$ su
    Mot de passe : 
    root@sd-38463:/var/www/ePhotograph/app# git clone git@github.com:graphicsxp/ePhotograph.git

### remove .htaccess in /web

### prepare symfony stuff

    sudo  php app/console assetic:dump --env=prod --no-debug

### set permissions on  /app/cache and /app/logs

    $ sudo chmod -R 777 app/cache app/logs

The above two steps can be put into a symfony.sh script:

php app/console assetic:dump --env=prod --no-debug
php app/console cache:clear --env=prod 
chmod -R 777 app/logs
chmod -R 777 app/cache

### install php accelerator

    apt-get install php-apc
and add to php.ini :

[APC]
apc.enabled=1

### hide php exposition 
expose_php = Off

