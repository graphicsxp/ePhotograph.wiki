src :  http://www.unixmen.com/install-lamp-with-1-command-in-ubuntu-1010-maverick-meerkat/

    sudo apt-get install tasksel
    sudo  tasksel


cloudflare module:

mod_cloudflare has a few software dependencies that need to be installed first:

`# apt-get install libtool apache2-dev`

Next, you should download the mod_cloudflare source to your server:

`# wget https://www.cloudflare.com/static/misc/mod_cloudflare/mod_cloudflare.c`

`# apxs -a -i -c mod_cloudflare.c`