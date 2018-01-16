https://serverfault.com/questions/285256/how-to-unban-an-ip-properly-with-fail2ban

Example for SSH in interactive mode.

type in bash:

fail2ban-client -i
then in interactive mode type:

status ssh
you'll get:

Status for the jail: ssh
|- Filter
|  |- Currently failed: 0
|  |- Total failed: 6
|  `- File list:    /var/log/auth.log
`- Actions
   |- Currently banned: 1
   |- Total banned: 2
   `- Banned IP list:   203.113.167.162
then type in fail2ban interactive mode:

set ssh unbanip 203.113.167.162
you'll get:

203.113.167.162
it means no longer 203.113.167.162 in ban list.