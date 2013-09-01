###To exclude my ip address from access logs:

in /etc/apache2/conf.d/other-vhosts-access-log:

CustomLog ${APACHE_LOG_DIR}/other_vhosts_access.log vhost_combined env=!dontlog

in /etc/apache2/apache2.conf:

SetEnvIf Remote_Addr "***\.***\.***\.***"  dontlog
SetEnvIf Remote_Addr "127\.0\.0\.1"  dontlog
SetEnvIf Remote_Addr "::1"  dontlog
