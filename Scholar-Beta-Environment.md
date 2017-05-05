Server: https://scholar-beta.uc.edu

GitHub (beta-stable branch): https://github.com/uclibs/scholar_uc/tree/beta-stable

### Directories:
* App: /opt/rails-apps/scholar_uc_beta
* Solr: /opt/solr
* Fedora: /opt/fedora-data

### Starting the application
* Start the rails app first
    1. `sudo su - webapp`
    1. `cd /opt/rails-apps/scholar_uc_beta`
    1. `bundle exec puma -b tcp://127.0.0.1:9292 -d`
    1. Ignore this step for now: `sidekiq -q ingest -q default -q event &`

* Start the nginx server
    * `sudo service nginx start` or restart with `sudo service nginx restart`

### Starting/stopping Solr (port 9501)
* Start: `sudo service solr start`
* Stop: `sudo service solr stop`

### Starting/stopping Fedora (port 8080)
* Start: `sudo service tomcat start`
* Stop: `sudo service tomcat stop`

### Deploying recent Git commits
1. `sudo su - webapp`
2. `cd /opt/rails-apps/scholar_uc_beta`
3. `git checkout develop`
4. `git pull`
5. `git checkout beta-stable`
6. `git merge develop`
7. `bundle install`
8. `bundle exec rake db:migrate` (if needed)
9. Restart the app server (see above)