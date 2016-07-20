**Concerns when working on Curate and Sufia 7:**

---

`/tmp/minter-state` file - deleting it whenever you are switching from Sufia development to Curate (app or gem) development. It doesn't look like it's a yaml file anymore, and the libraries in Curate are expecting it to be.

* Curate:  Ruby 2.1.6 - Rails 4.0.13
* Sufia7:  Ruby 2.3.0 - Rails 4.2.6  - Redhat 6.7 - Solr 6.1 - Fedora 4.5.1

---

### Prerequisites
Getting specs running for Sufia 7
* Reference : https://github.com/projecthydra/sufia/blob/master/.travis.yml
* Rails Apps location : /opt/rails-apps
* Create webapp user 
* install FITS:
   * http://projects.iq.harvard.edu/fits/downloads (0.8.5)
   * fits.sh as executable: chmod a+x fits.sh
   * Adding the full fits.sh path to your PATH (e.g., in your .bash_profile)
* install ImageMagick: yum install ImageMagick
* install phantomjs: https://smallbigcrazyblog.blogspot.com/
   * change 1.9.7 -> 2.1.1
* install RVM:
* install GIT:
* install nodejs: 
   * curl --silent --location https://rpm.nodesource.com/setup | bash -
   * sudo yum install nodejs
* install redis:
   * wget http://download.redis.io/releases/redis-2.8.3.tar.gz
   * tar xzvf redis-2.8.3.tar.gz
   * cd redis-2.8.3
   * make
   * sudo make install
* install java8: 
   * sudo yum install java-1.8.0-openjdk-devel
   * /usr/sbin/alternatives --config java
   * sudo /usr/sbin/alternatives --config javac



### Install Sufia 7 and Run Tests
1.  sudo su - webapp
1. `git clone git@github.com:projecthydra/sufia.git`

1. `cd sufia`

1. `git checkout master`

1. `rvm use 2.3.1`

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
