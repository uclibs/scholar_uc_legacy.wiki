After UCIT has created a new server, the following steps must be completed manually *before* deploying the Puppet scripts.

1. Get the latest updates:
<br />`sudo yum update`

1. Install packages needed my Puppet:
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
(comment out this line: `Defaults    requiretty`)`
<br />`sudo chmod u-w /etc/sudoers`

1. Stop and disable the firewall service:
<br />`sudo systemctl stop firewalld.service`
<br />`sudo systemctl disable firewalld.service`

1. Set SELinux to permissive mode
<br />`sudo vim /etc/selinux/config`
- SELINUX=permissive
- reboot server

1. Add the server's hostname to the hosts files
Add hostname to end of ipv4 and ipv6 lines of /etc/hosts

1. Configure Postfix
Configure postfix
- Edit /etc/postfix/main.cf: inet_protocols = ipv4
- sudo systemctl start postfix.service
- 

1. create users
Manually create tomcat and scholar users with correct UID and GID
- sudo useradd -u 498 tomcat
- sudo groupadd -g 500 tomcat

1. Reboot