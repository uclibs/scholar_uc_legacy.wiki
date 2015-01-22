#### Web servers (libhydpwl1, libhydpwl2, libhydqwl1, libhydqwl2, libhyddwl2)
* Apache logs
    * `/var/logs/httpd` (root access only)
* Rails app logs
    * `/srv/apps/curate_uc/log/production.log` (production and QA servers)
    * `/srv/apps/curate_uc/log/development.log` (dev server)
    * A bash script (/srv/apps/curate_uc/scripts/rotate_log.sh) is used to move the log file to the /srv/apps/curate_uc-logs directory on the first of the month and during deployments.

#### Fedora servers (libhydpfl1, libhydqfl1, libhyddal1)
* Tomcat logs
    * `catalina.<date>.log`
    * `localhost.<date>.log`
    * `localhost_access_log.<date>.txt`
* Fedora
    * `/usr/local/fedora/server/logs/fedora.log`

#### Solr servers (libhydpsl1, libhydqsl1, libhyddal1)
* Tomcat logs
    * `catalina.<date>.log`
    * `localhost.<date>.log`
    * `localhost_access_log.<date>.txt`
