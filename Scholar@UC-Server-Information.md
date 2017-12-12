### Sidekiq

_Runs on each web server.  Processes background jobs like attaching files to works, characterization, and creating derivatives._

Start
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/restart_sidekiq.sh production` (use `development` on scholar-dev)

Stop
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/kill_sidekiq.sh`

Check if it's running
* `ps -ef | grep sidekiq`

Logs
* /srv/apps/curate_uc/log/sidekiq.log