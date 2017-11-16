The following is a procedure for creating user accounts on scholar.uc.edu.

1. `ssh vbbssh.ad.uc.edu`

1. `ssh libschpwl1.private`

1. `sudo su - scholar`

1. `cd curate_uc`

1. `export PATH=$PATH:/srv/apps/.gem/ruby/2.4.0/bin`

1. `bundle exec rails console`

1. Adjust the variables below and paste them into the console:

        email = 'user@example.com'
        password = 'pass1234'
        first_name = 'John'
        last_name = 'Doe'
 
1. Copy and paste the code block below into the console:

        user = User.create email: email, first_name: first_name, last_name: last_name, password: password, password_confirmation: password
        user.save
exit

Test the new user's login and then put the credentials in a https://privnote.com and email them the link.