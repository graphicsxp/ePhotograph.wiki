- copy prettystory folder to joliehistoire-dev folder and to joliehistoire-prod folder

- rename prettystory folder to prettystory-bck

- point prettystory vhost to joliehistoire-dev

- rename database mariage (ou prettystory ?) to joliehistoire-dev

-copy joliehistoire-dev to joliehistoire-prod

- point folder joliehistoire-dev to new database joliehistoire-dev

- point folder joliehistoire-prod to new database joliehistoire-prod

- test

- remove noindex from joliehistoire-prod 

- in joliehistoire-prod database find all occurences of pretty-story.com and replace with joliehistoire.com

- change off-site url cdn in supercache to zone2.joliehistoirepho.netdna-cdn.com

- purge maxcdn cache

- change supercache cache location to /var/www/joliehistoire-prod/wp-content/cache/

- test

- drop database jolihistoire

