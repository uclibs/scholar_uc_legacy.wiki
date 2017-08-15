## Changes on the web server(s)

### ffmpeg
1. sudo -s
1. cd /opt
1. wget https://johnvansickle.com/ffmpeg/builds/ffmpeg-git-64bit-static.tar.xz
1. tar -xf ffmpeg-git-64bit-static.tar.xz
1. mv /usr/bin/ffmpeg /usr/bin/ffmpeg-old  
1. ~~ln -s /opt/ffmpeg-git-20170613-64bit-static/ffmpeg /usr/bin/ffmpeg~~  
1. ln -s /opt/ffmpeg-git-20170803-64bit-static/ffmpeg /usr/bin/ffmpeg
1. Test: `ffmpeg` (check version)

### ImageMagick
1. cd /etc/yum.repos.d/
1. sudo wget https://rpms.remirepo.net/enterprise/remi.repo
1. sudo yum --enablerepo=remi install ImageMagick6-libs ImageMagick6
1. ~~sudo mv /usr/local/bin/convert /usr/local/bin/convert-old~~  
1. sudo mv /usr/bin/convert /usr/bin/convert-old  *QA install*
1. sudo mv /usr/local/bin/mogrify /usr/local/bin/mogrify-old
1. Test: `convert -list configure` (look at delegates)

### Fits
1. sudo -s
1. cd /opt/fits
1. wget http://projects.iq.harvard.edu/files/fits/files/fits-0.8.5.zip
1. chmod a+x /opt/fits/fits-0.8.5/fits.sh
1. edit /etc/profile.d/fits.sh and change 0.6.2 to 0.8.5
1. Test: `fits.sh -v` (check version is 0.8.5)

### Phantomjs
1. sudo -s
1. cd /opt
1. wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
1. tar -xvf phantomjs-2.1.1-linux-x86_64.tar.bz2
1. sudo ln -s /opt/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/bin/
1. Test: `phantomjs -v` (check version is 2.1.1)

### Redis
1. sudo -s
1. yum remove redis
1. cd /opt
1. wget http://download.redis.io/releases/redis-2.8.3.tar.gz
1. tar -xzf redis-2.8.3.tar.gz
1. cd redis-2.8.3
1. make
1. make install
1. Test: `/usr/local/bin/redis-server` (check that it starts)

### Ruby
1. sudo -s
1. cd /opt
1. wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.1.tar.gz
1. tar -xzf ruby-2.4.1.tar.gz
1. cd ruby-2.4.1
1. ./configure --prefix=/usr
1. make
1. make install
1. Test: `ruby -v` (check version is 2.4.1)

### Passenger
1. sudo -s
1. gem install passenger -v 4.0.60
1. passenger-install-apache2-module
1. service httpd stop
1. edit httpd/conf.d/passenger.conf
    * change 2.1.0 to 2.4.0
    * change 4.0.45 to 4.0.60
1. service httpd start

## Changes on the Fedora server

### Fedora 4
1. sudo -s
1. cd /opt
1. wget http://repo1.maven.org/maven2/org/fcrepo/fcrepo-webapp/4.7.1/fcrepo-webapp-4.7.1.war
1. cd /mnt/hydra
1. mv fedora fedora-old
1. mkdir fedora
1. chown tomcat:tomcat fedora
1. cd /opt
1. ~~wget http://mirrors.ocf.berkeley.edu/apache/tomcat/tomcat-8/v8.5.16/bin/apache-tomcat-8.5.16.tar.gz~~  
1. wget https://archive.apache.org/dist/tomcat/tomcat-8/v8.5.16/bin/apache-tomcat-8.5.16.tar.gz  
1. tar xzf apache-tomcat-8.5.16.tar.gz
1. chown -R tomcat:tomcat /opt/apache-tomcat-8.5.16
1. cp fcrepo-webapp-4.7.1.war apache-tomcat-8.5.16/webapps/fedora.war
1. sudo su - tomcat
1. export CATALINA_BASE="/opt/apache-tomcat-8.5.16"; export CATALINA_HOME="/opt/apache-tomcat-8.5.16"; export CATALINA_TMPDIR="/opt/apache-tomcat-8.5.16/temp"; export CLASSPATH="/opt/apache-tomcat-8.5.16/bin/bootstrap.jar:/opt/apache-tomcat-8.5.16/bin/tomcat-juli.jar"
1. export JAVA_OPTS="-Dfcrepo.home=/mnt/hydra/fedora -Dfcrepo.modeshape.configuration=classpath:/config/file-simple/repository.json -Djava.awt.headless=true -XX:+UseG1GC -XX:+UseCompressedOops -XX:-UseLargePagesIndividualAllocation -XX:MaxPermSize=128M -Xms6000m -Xmx6000m -Djava.util.logging.config.file=/opt/apache-tomcat-8.5.16/conf/logging.properties -server"
1. /opt/apache-tomcat-8.5.16/bin/startup.sh

## Changes on the Solr server

### Solr
1. sudo -s
1. cd /opt
1. wget http://archive.apache.org/dist/lucene/solr/6.5.0/solr-6.5.0.tgz.md5
1. wget http://archive.apache.org/dist/lucene/solr/6.5.0/solr-6.5.0.tgz
(verify the checksum)
1. tar -xzf solr-6.5.0.tgz
1. solr-6.5.0/bin/install_solr_service.sh /opt/solr-6.5.0.tgz
1. service solr stop
1. vim /etc/default/solr.in.sh (set the port number)
1. chown -R solr /opt/solr-6.5.0
1. service solr start
1. su - solr
1. /opt/solr/bin/solr create -c collection1 -d basic_configs -p 8983
1. copy schema.xml and solrconfig.xml from the web server at /srv/apps/scholar_uc_beta/solr/config/ to /var/solr/data/collection1/conf/
1. exit
1. service solr stop
1. service solr start