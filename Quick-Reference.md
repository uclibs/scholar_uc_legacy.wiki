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