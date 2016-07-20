**Concerns when working on Curate and Sufia 7:**

---

`/tmp/minter-state` file - deleting it whenever you are switching from Sufia development to Curate (app or gem) development. It doesn't look like it's a yaml file anymore, and the libraries in Curate are expecting it to be.

---

### Prerequisites
Getting specs running for Sufia 7
* install phantomjs: http://phantomjs.org

### Install Sufia 7 and Run Tests
1. `git clone git@github.com:projecthydra/sufia.git`

1. `cd sufia`

1. `git checkout master`

1. `rvm use 2.3.1`

1. `gem install rails -v 4.2.6`

1. `bundle install`

1. edit tasks/noid.rake (edit file to use the path to noid_tasks.rake on your machine) 
    * to get gem path, use: `bundle show active_fedora-noid`
    * +load "PATH_TO_GEM/lib/tasks/noid_tasks.rake"

1. `rake engine_cart:generate`

1. start redis in a new window, working directory doesn't matter: `redis-server`

1. Start Solr in a new terminal
    1. `cd .internal_test_app` 
    1. `solr_wrapper -d solr/config/ --collection_name hydra-test -p 8985`

1. Start Fedora in a new window
    1. navigate to sufia's parent directory 
    1. `fcrepo_wrapper -p 8986`

1. `cd sufia`

1. `rake spec`
