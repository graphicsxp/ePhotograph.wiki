14.04 : http://blog.mattbrock.co.uk/hardening-the-security-on-ubuntu-server-14-04/

http://www.thefanclub.co.za/how-to/how-secure-ubuntu-1204-lts-server-part-1-basics

and securing APACHE with mod-evasive:
http://www.techrepublic.com/blog/smb-technologist/secure-your-apache-server-from-ddos-slowloris-and-dns-injection-attacks/

then limit number of apache child processes:
               `nano /etc/apache2/apache2.conf `
change MaxClients for worker MPM and prefork MPM to 50 and 10 respectively

# 1. Firewall - UFW
`sudo apt-get install ufw`

Allow SSH and Http services.
`sudo ufw allow ssh`
`sudo ufw allow http`

Enable the firewall.
`sudo ufw enable`

Check the status of the firewall.
`sudo ufw status verbose`

#  2. Secure shared memory.

`sudo vi /etc/fstab`

add

`tmpfs     /dev/shm     tmpfs     defaults,noexec,nosuid     0     0`

#   3. Protect su by limiting access only to admin group.

`sudo groupadd admin`
` sudo adduser admsam`
`sudo usermod -a -G admin admsam`
`sudo dpkg-statoverride --update --add root admin 4750 /bin/su`

#   4. SSH Hardening - disable root login and change port.

`sudo vi /etc/ssh/sshd_config`

add

`Port <ENTER YOUR PORT>`
`Protocol 2`
`PermitRootLogin no`
`DebianBanner no`

open new port on firewall and disable old port:

`sudo ufw allow <port>`
`sudo ufw deny <port>`

`sudo /etc/init.d/ssh restart`

#   5.Harden network with sysctl settings.

`sudo vi /etc/sysctl.conf`

`# IP Spoofing protection`
`net.ipv4.conf.all.rp_filter = 1`
`net.ipv4.conf.default.rp_filter = 1`

`# Ignore ICMP broadcast requests`
`net.ipv4.icmp_echo_ignore_broadcasts = 1`

`# Disable source packet routing`
`net.ipv4.conf.all.accept_source_route = 0`
`net.ipv6.conf.all.accept_source_route = 0 `
`net.ipv4.conf.default.accept_source_route = 0`
`net.ipv6.conf.default.accept_source_route = 0`

`# Ignore send redirects`
`net.ipv4.conf.all.send_redirects = 0`
`net.ipv4.conf.default.send_redirects = 0`

`# Block SYN attacks`
`net.ipv4.tcp_syncookies = 1`
`net.ipv4.tcp_max_syn_backlog = 2048`
`net.ipv4.tcp_synack_retries = 2`
`net.ipv4.tcp_syn_retries = 5`

`# Log Martians`
`net.ipv4.conf.all.log_martians = 1`
`net.ipv4.icmp_ignore_bogus_error_responses = 1`

`# Ignore ICMP redirects`
`net.ipv4.conf.all.accept_redirects = 0`
`net.ipv6.conf.all.accept_redirects = 0`
`net.ipv4.conf.default.accept_redirects = 0 `
`net.ipv6.conf.default.accept_redirects = 0`

`# Ignore Directed pings`
`net.ipv4.icmp_echo_ignore_all = 1`

reload sysctl:

`sudo sysctl -p`

#  7. Disable Open DNS Recursion and Remove Version Info  - BIND DNS Server

`sudo vi /etc/bind/named.conf.options`

`recursion no;`
`version "Not Disclosed";`   --> DONT DO THAT !!!!!! 

restart BIND

`sudo /etc/init.d/bind9 restart`

#   8.  Prevent IP Spoofing.

`sudo vi /etc/host.conf`

add

`order bind,hosts`
`nospoof on`


follow: 
http://www.thefanclub.co.za/how-to/how-install-apache2-modsecurity-and-modevasive-ubuntu-1204-lts-server
