### Purge the Fedora repository
1. Log into the appropriate Fedora server (dev or QA - **DO NOT WIPE PRODUCTION**)

1. Switch to the Tomcat user:<br />`sudo su - tomcat`

1. Stop Tomcat:<br />`/opt/apache-tomcat-8.5.16/bin/shutdown.sh`

1. Delete Fedora content:<br />`rm -rf /mnt/hydra/fedora/*`

1. Set the Tomcat environment variables:<br />`export CATALINA_BASE="/opt/apache-tomcat-8.5.16"; export CATALINA_HOME="/opt/apache-tomcat-8.5.16"; export CATALINA_TMPDIR="/opt/apache-tomcat-8.5.16/temp"; export CLASSPATH="/opt/apache-tomcat-8.5.16/bin/bootstrap.jar:/opt/apache-tomcat-8.5.16/bin/tomcat-juli.jar"` 

1. Set the Fedora environment variables:<br />`export JAVA_OPTS="-Dfcrepo.home=/mnt/hydra/fedora -Dfcrepo.modeshape.configuration=classpath:/config/file-simple/repository.json -Djava.awt.headless=true -XX:+UseG1GC -XX:+UseCompressedOops -XX:-UseLargePagesIndividualAllocation -XX:MaxPermSize=128M -Xms6000m -Xmx6000m -Djava.util.logging.config.file=/opt/apache-tomcat-8.5.16/conf/logging.properties -server"`

1. Start Tomcat:<br />`/opt/apache-tomcat-8.5.16/bin/startup.sh`

### Clear the Solr index

1. Log into the Solr server (dev or QA)

1. Clear the Solr index:<br />`curl http://localhost:8983/solr/collection1/update?commit=true -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>'`

### Purge the app's rails database
1. Log into the appropriate web server (dev or QA)

1. Switch to the curate user:<br />`sudo su - curate`

1. Change to the app directory:<br />`cd /srv/apps/curate_uc`

1. Set the environment for bundler:<br />`export PATH=$PATH:/srv/apps/.gem/ruby/2.4.0/bin`

1. Reset and migrate the database:<br />`bundle exec rake db:drop RAILS_ENV=development` (Use `production` for QA/prodution)<br />`bundle exec rake db:create RAILS_ENV=development` (Use `production` for QA/prodution)<br />`bundle exec rake db:migrate RAILS_ENV=development` (Use `production` for QA/prodution)
    * Alternative in MySQL:<br />`drop database curate;`<br />`create database curate;`

1. Restart the app (run this command on each of the load balanced servers):<br />`touch /srv/apps/curate_uc/tmp/restart.txt`

1. Restart Sidekiq (run this command on each of the load balanced servers):<br />`script/restart_sidekiq.sh development` (Use `production` for QA)