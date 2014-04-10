#### Sandbox Gem Updates Procedure

1. On a local machine (not sandbox)
    1. Pull down changes from the "develop" branch `checkout develop; git pull origin`
    1. Create and create a new local branch called "gem-updates" `git checkout -b gem-updates`
    1. Make any needed edits to the Gemfile
    1. Run bundle update (make note of updated gems) `bundle update`
    1. Check if database migrations are needed `rake db:migrate`
    1. Check to see if generators need to be run or config files needs to be changed/created.
    1. Test the app on the local machine.
    1. Commit the changes `git add .; git commit -m "Update gems"`
    1. Push to GitHub `git push origin gem-updates`
1. On GitHub
    1. Open a pull request
    1. Merge the pull request into the "develop" branch
    1. Delete the "gem-updates" branch
1. On the sandbox
    1. Shut down the rails app
    1. From the application's directory, pull down changes from the remote develop branch `git pull`
    1. Switch to the "webapp" user `sudo -u webapp -s; source ~/.rvm/scripts/rvm`
    1. Run bundle update `bundle update`
    1. Check if database migrations are needed `rake db:migrate`
    1. Start the rails app `rails server -p 3001 -d`
    1. Test that everything is working
1. Write and publish the changelog.

System Updates
* Puppet
