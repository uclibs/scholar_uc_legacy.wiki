### Sidekiq

Start
* ssh into web server
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/restart_sidekiq.sh production` (use `development` on scholar-dev)

Stop
* ssh into web server
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/kill_sidekiq.sh`

Logs
* /srv/apps/curate_uc/log/sidekiq.log