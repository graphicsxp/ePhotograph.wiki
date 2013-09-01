to exclude my ip address from access logs:

in /etc/apache2/conf.d/other-vhosts-access-log:

# Define an access log for VirtualHosts that don't define their own logfile
CustomLog ${APACHE_LOG_DIR}/other_vhosts_access.log vhost_combined env=!dontlog

in /etc/apache2/apache2.conf:

#Directive to exclude my own IP Address from logs
SetEnvIf Remote_Addr "***\.***\.***\.***"  dontlog

