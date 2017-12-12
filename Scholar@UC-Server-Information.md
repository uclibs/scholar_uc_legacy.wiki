### Fedora

_Object store for content in Scholar@UC._

Runs on these servers
* libschpfl1
* libschqfl1
* libschdal1

Start
* `sudo su - tomcat`
* `/mnt/hydra/fcrepo/etc/fcrepo_start.sh`

Stop
* `sudo su - tomcat`
* `/opt/tomcat/bin/shutdown.sh`

Check if it's running
* `ps -ef | grep java | grep fcrepo`

Ports
* 8080

Data
* /mnt/hydra/fcrepo/data
* MySQL database

Configuration

Logs

Dependencies
* Tomcat

Web interface
* Tunnel through vbbssh to fedora server: `ssh vbbssh.ad.uc.edu -L 8080:libschqfl1:8080`
* In browser visit `http://localhost:8080/fedora`

***

### Sidekiq

_Processes background jobs like attaching files to works, characterization, and creating derivatives._

#### Runs on each web server
* libschpwl1 & libschpwl2 (scholar.uc.edu)
* libschqwl1 & libschqwl2 (scholar-qa.uc.edu)
* libschdwl1 (scholar-dev.uc.edu)

#### Start
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/restart_sidekiq.sh production` (use `development` on scholar-dev)

#### Stop
* `sudo su - scholar`
* `cd /srv/apps/curate_uc`
* `script/kill_sidekiq.sh`

#### Check if it's running
* `ps aux | grep sidekiq | grep busy | grep -v grep`

#### Ports
* (none)

#### Configuration
* /srv/apps/curate_uc/config/sidekiq.yml
* /srv/apps/curate_uc/script/restart_sidekiq.sh (last line)

#### Logs
* /srv/apps/curate_uc/log/sidekiq.log

#### Dependencies
* Redis
* Fits
* Imagemagick
* ffmpeg
* LibreOffice

#### Web Interface
* Tunnel to the web server
   * Ex. `ssh vbbssh.ad.uc.edu -L 8000:libschqwl1:80`
* Visit `http://localhost:8000`
* Log in as an admin user
* Visit `http://localhost:8000/sidekiq`