###Scholar@UC

#####Run entire test suite on Curate Gem
1. `cd curate_fork`
1. `bundle exec rake jetty:start`
1. `bundle exec rake spec` or if the test app doesn't exist yet `bundle exec rake clean generate spec`
1. `bundle exec rake spec`

#####Run some tests on Curate Gem
1. `cd curate_fork`
1. `bundle exec rake jetty:start`
1. `BUNDLE_GEMFILE=./spec/internal/Gemfile bundle exec rspec path/to/spec.rb:LINE`

#####Run entire test suite on Scholar application
1. `cd scholar_uc`
1. `bundle exec rake jetty:start`
1. `bundle exec rake spec`

#####Run some tests on Scholar application
1. `cd scholar_uc`
1. `bundle exec rake jetty:start`
1. `rspec path/to/spec.rb:LINE`

***

###Ruby on Rails

#####Rails Console 
* Find a user: `User.find_by_email('user@exmaple.com')`
* Find a user by a column: `User.where(email: 'user@example.com')`
* Display certain fields: `User.select('first_name,last_name,email').all`
* Display results in yaml format: `y User.all`
* Mass update a column for multiple users: `User.update_all(department: 'IT')`
* Grep methods for a class: `User.methods.grep(/email/)`

#####Comment out an entire block of code
* Put `=begin` above first line and `=end` below last line.

***

###Miscellaneous 

#####Sync a copy of your local development files to Larry
1. `rsync -avz -e ssh --delete /path/to/files username@larry.libraries.uc.edu:~/path/to/files`