#### Sandbox Gem Updates Procedure

1. On a local machine (not sandbox)
    1. Pull down changes from the "develop" branch
    1. Create and checkout a new local branch called "Gem updates".
    1. Make any needed edits to the "Gemfile"
    1. Run bundle update (make note of updated gems).
    1. Check to see if generators need to be run or config files needs to be changed/created.
    1. Test the app on the local machine.
    1. Commit the changes.
    1. Push to GitHub.
1. On GitHub
    1. Open a pull request.
    1. Merge the pull request into the "develop" branch
    1. Delete the "Gem updates" branch.
1. On the sandbox
    1. Shut down the rails app.
    1. From the application's directory, pull down changes from the remote develop branch.
    1. Switch to the "webapp" user and run bundle update.
    1. Start the rails app.
    1. Test that everything is working.
1. Write and publish the changelog.

System Updates
* Puppet
