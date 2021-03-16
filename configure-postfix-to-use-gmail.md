https://rtcamp.com/tutorials/linux/ubuntu-postfix-gmail-smtp/

if not working:

`service sendmail stop
service postfix restart
service sendmail start`


when mail is not sent :  

check queue :   `mailq`
get the message id and to view the message : `postcat -vq MESSAGE_ID` 