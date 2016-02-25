- copy prettystory folder to joliehistoire-dev folder and to joliehistoire-prod folder -> done

- rename prettystory folder to prettystory-bck -> done
 
- point prettystory vhost to joliehistoire-dev  -> done

- rename database mariage (ou prettystory ?) to joliehistoire-dev  -> done

-copy joliehistoire-dev to joliehistoire-prod  -> done

- point folder joliehistoire-dev to new database joliehistoire-dev  -> done

- point folder joliehistoire-prod to new database joliehistoire-prod  -> done

- test  -> OK

- remove noindex from joliehistoire-prod  -> done

- in joliehistoire-prod database find all occurences of pretty-story.com and replace with joliehistoire.com   -> done

 UPDATE wp_postmeta SET meta_value = replace(meta_value,'http://www.joliehistoire','http://www.pretty-story');
UPDATE wp_posts SET post_content = replace(post_content, 'http://www.joliehistoire', 'http://www.pretty-story');
UPDATE wp_posts SET guid = replace(guid, 'http://www.joliehistoire','http://www.pretty-story');
UPDATE wp_options SET option_value = replace(option_value, 'http://www.joliehistoire', 'http://www.pretty-story') WHERE option_name = 'home' OR option_name = 'siteurl';

- update 301 redirections in joliehistoire vhost -> done


- switch pretty-story vhost to point to joliehistoire-dev -> done

- change sitemap url in robots.txt and change disallow to allow -> done

- switch joliehistoire vhost to point to joliehistoire-prod

- change supercache cache location to /var/www/joliehistoire-prod/wp-content/cache/

- change off-site url cdn in supercache to zone2.joliehistoirepho.netdna-cdn.com

- purge maxcdn cache 

- purge supercache and rebuild cache

- test

- drop database jolihistoire


