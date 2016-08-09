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

### Install Sufia 7 Test App
* Rails Apps location : /opt/rails-apps
1. `sudo su - webapp`

1. `cd /opt/rails-apps`

1. `git clone https://github.com/projecthydra/sufia.git`

1. `cd sufia`

1. `git checkout master`

1. `rvm use 2.2.0`

1. `gem install bundler -v 1.7.9`

1. `bundle install`

1. `bundle exec rake engine_cart:generate`

### Run the Sufia tests
1. Start Fedora: `fcrepo_wrapper --no-jms -p 8986 &`
1. Start Solr test instance:
    1. `cd .internal_test_app`
    1. `solr_wrapper -d solr/config/ --collection_name hydra-test -p 8985 &`
1. `cd ..`
1. `bundle exec rake spec`

### Run the test app
1. Start Fedora: `fcrepo_wrapper --no-jms -p 8986 &`
1. Start Solr development instance:
    1. `cd .internal_test_app`
    1. `solr_wrapper -d solr/config/ --collection_name hydra-development -p 8985 &`
1. `RAILS_ENV=development rails server -p 4000 -b 0.0.0.0 -d`
1. In your browser navigate to `http://curly.libraries.uc.edu:4000`

###Sufia Features

* DOIs (we use EZID)
* Work types (more than generic)
* Repository manager (We have a special user that can edit all works - was told at some point in the UX group led by M. Tribone that this may not exist?)
* Versioning of files exposed to UI
* Email system that can trigger emails with specific events
* CC license chooser (should be easy to plug in where others might just put a link to a help page.)
* ORCID integration with user profiles (this is still in process for our version of Curate)
* IIIF display of images (we're using Loris and Open Sea Dragon and have a view on the show page as well as a full screen option)

