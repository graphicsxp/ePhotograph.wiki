src :  http://www.unixmen.com/install-lamp-with-1-command-in-ubuntu-1010-maverick-meerkat/

    sudo apt-get install tasksel
    sudo  tasksel


Now check if php is working :

    $sudo vi /var/www/info.php

<?php

// Show all information, defaults to INFO_ALL
phpinfo();

?>

    sudo  apt-get  install  phpmyadmin

install php pear extension

    sudo apt-get install php-pear
    sudo apt-get install php5-dev
    sudo apt-get install libcurl3-openssl-dev

install xdebug extension

    sudo pecl install xdebug

configure xdebug  (src :http://ubuntuforums.org/showthread.php?t=525257)

    find / -name 'xdebug.so' 2> /dev/null
       /usr/lib/php5/20100525+lfs/xdebug.so

    sudo gedit /etc/php5/apache2/php.ini


Add the following line:
     zend_extension="/usr/lib/php5/20060613/xdebug.so"
     xdebug.remote_enable=true
     xdebug.remote_port="9000"

     sudo /etc/init.d/apache2 restart


Install git

     sudo apt-get install git

Install jdk (for netbeans)  http://stackoverflow.com/questions/14788345/how-to-install-jdk-on-ubuntulinux


Install nodejs

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs


Install uglify-js and uglifycss

    sudo  npm install -g uglify-js
    sudo  npm install -g uglifycss