The following is a procedure for creating user accounts on scholar.uc.edu.

1. `ssh vbbssh.ad.uc.edu`

1. `ssh libhydpwl1.private`

1. `sudo su - curate`

1. `cd curate_uc`

1. `export PATH=$PATH:/srv/apps/.gem/ruby/2.1.0/bin`

1. `bundle console`

1. In the console, enter the variables below using the new user's information:
    * >> `email = 'user@example.com'`
    * >> `password = 'pass1234'`
    * >> `first_name = 'John'`
    * >> `last_name = 'Doe'`

1. >> `user = User.create user_does_not_require_profile_update: true, email: email, first_name: first_name, last_name: last_name, password: password, password_confirmation: password`

1. >> `profile = Profile.new depositor: email`

1. >> `profile.apply_depositor_metadata(user.user_key)

1. >> `profile.read_groups = [Hydra::AccessControls::AccessRight::PERMISSION_TEXT_VALUE_PUBLIC]

1. >> `profile.save`

1. >> `person = Person.new depositor: email, email: email, profile: profile`

1. >> `person.apply_depositor_metadata(user.user_key)

1. >> `person.read_groups = [Hydra::AccessControls::AccessRight::PERMISSION_TEXT_VALUE_PUBLIC]    

1. >> `person.save`         

1. >> `user.repository_id = person.pid`

1. >> `user.save`

1. >> `exit` (quit the console)

Test the new user's login and then put the credentials in a https://privnote.com and email them the link.