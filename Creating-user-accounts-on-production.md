The following is a temporary procedure for creating user accounts on scholar.uc.edu.

1. `ssh vbbssh.ad.uc.edu`
1. `ssh libhydpwl1.private`
1. `sudo su - curate`
1. `cd curate_uc`
1. `export PATH=$PATH:/srv/apps/.gem/ruby/2.1.0/bin`
1. Edit the Gemfile to use the Curate gem sha from the develop branch instead of master.
1. `bundle install`
1. `touch tmp/restart.txt`
1. `exit`
1. `exit`
1. Repeat steps 2-10 for libhydpwl2.private
1. Go to https://scholar.uc.edu/users/sign_up and create the user(s).
1. Repeat steps 2-10 for libhydpwl2.private/libhydpwl2.private and edit the Gemfile back to it's original state.

Put the new user's credentials in a https://privnote.com and email them the link.