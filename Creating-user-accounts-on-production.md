The following is a procedure for creating user accounts on scholar.uc.edu.

1. `ssh vbbssh.ad.uc.edu`
1. `ssh libhydpwl1.private`
1. `sudo su - curate`
1. `cd curate_uc`
1. `export PATH=$PATH:/srv/apps/.gem/ruby/2.1.0/bin`
1. `bundle console`
1. Enter the variables below using the new user's information:
    1. `email = 'user@example.com'`
    1. `password = 'pass1234'`
    1. `first_name = 'John'`
    1. `last_name = 'Doe'`
1. `user = User.create user_does_not_require_profile_update: true, email: email, first_name: first_name, last_name: last_name, password: password, password_confirmation: password`
1. `profile = Profile.new depositor: email`
1. `person = Person.new depositor: email, email: email`    
1. `person.save`         
1. `profile.save`
1. `user.repository_id = person.pid`
1. `user.save`

Test the new user's login and then put the credentials in a https://privnote.com and email them the link.