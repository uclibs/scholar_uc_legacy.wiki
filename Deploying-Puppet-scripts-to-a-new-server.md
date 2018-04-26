After UCIT has created a new server, the following steps must be completed manually *before* deploying the Puppet scripts.

1. Get the latest updates:
<br />`sudo yum update`

1. Install packages needed by Puppet:
<br />`sudo yum install openssl-devel zlib-devel gcc gcc-c++ git`

1. Install ruby:
<br />`cd ~`
<br />`wget http://digital.libraries.uc.edu/puppet/scholar/ruby-2.4.1.tar.gz`
<br />`tar -xzf ruby-2.4.1.tar.gz`
<br />`cd ruby`
<br />`./configure --prefix=/usr`
<br />`make`
<br />`sudo /usr/bin/make install`
<br />`ruby -v`

1. Install Puppet:
<br />`cd ~`
<br />`sudo gem install puppet -v 4.5.3`
<br />`puppet --version`

1. Relax restrictions for using sudo: 
<br />`sudo chmod u+w /etc/sudoers`
<br />`sudo vim /etc/sudoers`
(comment out this line: `Defaults    requiretty`)
<br />`sudo chmod u-w /etc/sudoers`

1. Stop and disable the firewall service:
<br />`sudo systemctl stop firewalld.service`
<br />`sudo systemctl disable firewalld.service`

1. Set SELinux to permissive mode
<br />`sudo vim /etc/selinux/config`
<br /> Set `SELINUX=permissive`

1. Add the server's hostname to the hosts files
<br />`sudo vim /etc/hosts`
<br />Add the server's hostname to end of both the ipv4 and ipv6 lines

1. Configure Postfix
<br />`sudo vim /etc/postfix/main.cf`
<br />Set `inet_protocols = ipv4` and save
<br />`sudo systemctl start postfix.service`

1. If users with specific UIDs or GIDs are needed, manually create them
<br />These are typically the `tomcat` or `scholar` users
<br />`sudo useradd -u 498 tomcat`
<br />`sudo groupadd -g 500 tomcat`

1. Reboot
<br />`sudo reboot`

### Deploying Puppet scripts
1. `cd ~`

1. Clone the scholar-puppet-vagrant repo:
<br />`git clone https://git.uc.edu/UCLIBS/scholar-puppet-vagrant.git`
<br />`cd scholar-puppet-vagrant`
<br />`git checkout scholar-3-update`

1. Try a *test* deploy (this won't make any actual changes):
```
sudo puppet apply --modulepath=/home/hortongn/scholar-puppet-vagrant/modules --verbose --debug --noop /home/hortongn/scholar-puppet-vagrant/environments/test/manifests/default.pp
```

1. If there are no errors, run the command again without the `--noop` option:
```
sudo puppet apply --modulepath=/home/hortongn/scholar-puppet-vagrant/modules --verbose --debug /home/hortongn/scholar-puppet-vagrant/environments/test/manifests/default.pp
```

### After Puppet deploy
* Configure Shibboleth
    * create /etc/httpd/conf.d/shib.conf
        * Contents: `LoadModule mod_shib /usr/lib64/shibboleth/mod_shib_24.so`
    * Copy shibboleth2.xml and attribute-map.xml from old server to /etc/shibboleth
    * Copy sp-cert.pem and sp-key.pem from old server to /etc/shibboleth
    * Add the `<Location /Shibboleth.sso>` and `<Location /users/auth/shibboleth/callback>` sections to the /etc/httpd/conf.d/25-* files
    * sudo systemctl enable shibd.service

* Customize the amount of RAM Solr uses (set `SOLR_JAVA_MEM` in /etc/default/solr.in.sh)

* Set services to start at boot (if not already configured)
   * Fedora
   * Shibboleth
   * Solr
   * Redis
   * Apache

* Configure Fedora logging location

* Set up cron jobs

### After Puppet UCIT changes
* Enable monthly reboots and RedHat patches

* Enable alerts for low disk space

* Allow login for our department and UCIT staff

* Delete any unneeded VM snapshots

* Remove any older servers