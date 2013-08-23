src :  http://www.unixmen.com/install-lamp-with-1-command-in-ubuntu-1010-maverick-meerkat/

    sudo apt-get install tasksel
    sudo  tasksel


Now check if php is working :

    $sudo vi /var/www/info.php

    sudo  apt-get  install  phpmyadmin

install php pear extension

    sudo apt-get install php-pear
    sudo apt-get install php5-dev
    sudo apt-get install libcurl3-openssl-dev

install xdebug extension

    sudo pecl install xdebug

configure xdebug  (src :http://ubuntuforums.org/showthread.php?t=525257)

    find / -name 'xdebug.so' 2> /dev/null
