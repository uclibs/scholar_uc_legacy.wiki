**Concerns when working on Curate and Sufia 7:**

---

`/tmp/minter-state` file - deleting it whenever you are switching from Sufia development to Curate (app or gem) development. It doesn't look like it's a yaml file anymore, and the libraries in Curate are expecting it to be.

---

Getting specs running for Sufia 7

```
(install phantomjs first)

git clone git@github.com:projecthydra/sufia.git

cd sufia

git checkout tags/v7.0.0.beta4

rvm use 2.3.1

gem install rails -v 4.2.6

bundle install

# edit tasks/noid.rake (edit file to use the path to noid_tasks.rake on your machine) - to get gem path, use:
# bundle show active_fedora-noid
-load "#{af_noid.gem_dir}/lib/tasks/noid_tasks.rake"
+load "PATH_TO_GEM/lib/tasks/noid_tasks.rake"

rake engine_cart:generate

cd .internal_test_app

solr_wrapper -d solr/config/ --collection_name hydra-test -p 8985

cd ../..

fcrepo_wrapper -p 8986

cd sufia

rake spec
```

---