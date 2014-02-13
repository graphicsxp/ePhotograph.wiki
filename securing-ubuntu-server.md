http://www.thefanclub.co.za/how-to/how-secure-ubuntu-1204-lts-server-part-1-basics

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

