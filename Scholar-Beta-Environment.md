Server: https://scholar-beta.uc.edu

GitHub (beta-stable branch): https://github.com/uclibs/scholar_uc/tree/beta-stable

Directories:
* App: /opt/rails-apps/scholar_uc_beta
* Solr: /opt/solr
* Fedora: /opt/fedora-data

Starting the application
* Start the rails app first
    * `sudo su - webapp`
    * `cd /opt/rails-apps/scholar_uc_beta`
    * `bundle exec puma -b tcp://127.0.0.1:9292 -d`
    * Ignore this step for now: `sidekiq -q ingest -q default -q event &`

* Start the nginx server
    * `sudo service nginx start` or restart with `sudo service nginx restart`

Starting/stopping Solr (port 9501)
* Start: `sudo service solr start`
* Stop: `sudo service solr stop`

Starting/stopping Fedora (port 8080)
* Start: `sudo service tomcat start`
* Stop: `sudo service tomcat stop`

