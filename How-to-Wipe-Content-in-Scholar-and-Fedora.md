### Purge the Fedora repository
1. Log into the appropriate database server (dev, QA, or Production)

1. Stop Tomcat:<br />`sudo service tomcat stop`

1. Delete content from the datastreamStore directory:<br />`sudo rm -rf /usr/local/fedora/data/datastreamStore/*`

1. Delete content from the objectStore directory:<br />`sudo rm -rf /usr/local/fedora/data/objectStore/*`

1. Switch to the Tomcat user: `sudo su - tomcat`

1. Set the Fedora and Tomcat environment variables:<br />`export FEDORA_HOME=/usr/local/fedora`<br />`export CATALINA_HOME=/usr/local/tomcat`

1. Run the fedora-rebuild script twice (choose option #1 the first time and option #2 the second time):<br />`/usr/local/fedora/server/bin/fedora-rebuild.sh`

1. Exit the Tomcat user:<br />`exit`

1. Start Tomcat:<br />`sudo service tomcat start`

### Purge the rails database
sudo su - curate
cd /srv/apps/curate_uc
bundle exec rake db:reset RAILS_ENV=development
bundle exec rake db:migrate RAILS_ENV=development
Alternative in MySQL
drop database curate;
create database curate;
Clear the Solr index
curl http://<hostname>:8080/solr/repository/update?commit=true -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>'
Restart Apache
sudo service httpd start
