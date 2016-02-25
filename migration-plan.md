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

 UPDATE wp_postmeta SET meta_value = replace(meta_value,'http://www.joliehistoire','http://www.pretty-story');
UPDATE wp_posts SET post_content = replace(post_content, 'http://www.joliehistoire', 'http://www.pretty-story');
UPDATE wp_posts SET guid = replace(guid, 'http://www.joliehistoire','http://www.pretty-story');
UPDATE wp_options SET option_value = replace(option_value, 'http://www.joliehistoire', 'http://www.pretty-story') WHERE option_name = 'home' OR option_name = 'siteurl';






- change off-site url cdn in supercache to zone2.joliehistoirepho.netdna-cdn.com

- purge maxcdn cache

- change supercache cache location to /var/www/joliehistoire-prod/wp-content/cache/

- test

- drop database jolihistoire

-change sitemap url in robots.txt and change disallow to allow
