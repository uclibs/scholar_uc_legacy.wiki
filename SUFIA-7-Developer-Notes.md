**Concerns when working on Curate and Sufia 7:**

---

`/tmp/minter-state` file - deleting it whenever you are switching from Sufia development to Curate (app or gem) development. It doesn't look like it's a yaml file anymore, and the libraries in Curate are expecting it to be.

* Curate:  Ruby 2.1.6 - Rails 4.0.13
* Sufia7:  Ruby 2.2.0 - Rails 4.2.6  - Redhat 6.7 - Solr 6.1 - Fedora 4.5.1

---

### Prerequisites
Getting specs running for Sufia 7
* Create webapp user and switch to it
    * `sudo su - webapp`
* Install FITS:
    1. http://projects.iq.harvard.edu/fits/downloads (0.8.5)
    1. Extract to webapp user's home directory 
    1. Make fits.sh executable: `chmod a+x fits.sh`
    1. Add fits.sh to the webapp user's path (put in .bash_profile)
* Install ImageMagick: `sudo yum install ImageMagick`
* Install phantomjs (2.1.1):
    1. Download https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
    1. `tar -xvf phantomjs-2.1.1-linux-x86_64.tar.bz2`
    1. `cd phantomjs-2.1.1-linux-x86_64`
    1. `sudo cp phantomjs /usr/bin`
    1. Test with `phantomjs -v`
* install RVM
* install GIT
* install nodejs: 
   1. curl --silent --location https://rpm.nodesource.com/setup | bash -
   1. `sudo yum install nodejs`
* install redis:
   1. Download http://download.redis.io/releases/redis-2.8.3.tar.gz
   1. `tar xzvf redis-2.8.3.tar.gz`
   1. `cd redis-2.8.3`
   1. `make`
   1. `sudo make install`
   1. Start redis with `sudo /usr/local/bin/redis-server --daemonize yes`
* install Java 8: 
   * `sudo yum install java-1.8.0-openjdk-devel`
   * `sudo /usr/sbin/alternatives --config java`
   * `sudo /usr/sbin/alternatives --config javac`

### Install Sufia 7 and Run Tests on Curly
* Rails Apps location : /opt/rails-apps

1. `sudo su - webapp`
1. `git clone git@github.com:projecthydra/sufia.git`

1. `cd sufia`

1. `git checkout master`

1. `rvm use 2.2`

1. `gem install rails -v 4.2.6`

1. `bundle install`

1. (local) edit tasks/noid.rake (edit file to use the path to noid_tasks.rake on your machine) 
    * to get gem path, use: `bundle show active_fedora-noid`
    * +load "PATH_TO_GEM/lib/tasks/noid_tasks.rake"

1. `rake engine_cart:generate`

1. start redis in a new window, working directory doesn't matter: `redis-server`  
    1. sudo service redis start

1. Start Solr in a new terminal
    1. `cd .internal_test_app` 
    1. test : `solr_wrapper -d solr/config/ --collection_name hydra-test -p 8985 &`
    1. development : `solr_wrapper -d solr/config/ --collection_name hydra-development -p 8983 &`

1. Start Fedora in a new window
    1. navigate to sufia's parent directory 
    1. test : `fcrepo_wrapper -p 8986 &`
    1. development : `fcrepo_wrapper -p 8984 &`

1. `cd sufia`

1. `rake spec`
