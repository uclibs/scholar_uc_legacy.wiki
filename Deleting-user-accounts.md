**Note:** Deleting a user can have unintended consequences when there are delegates, groups, and other things tied to that user.

1. Ssh into one of the dev/QA/production web servers.

1. Change to the curate user:<br />`sudo su - curate`

1. Change to the application directory:<br />`cd /srv/apps/curate_uc`

1. Set the path to find bundler:<br />`export PATH=$PATH:/srv/apps/.gem/ruby/2.1.0/bin`

1. Star the rails console:<br />`bundle exec rails console`

1. Find the user's **user** record:<br />Example: `User.select('first_name, last_name, repository_id').where(email: 'user@example.com')`

1. Look at the name returned and verify it's the correct user to delete.  The repository_id value returned in the previous step can be used as the pid to find and delete the user's **person** record:<br />Example: `Person.where(pid: 'sufia:xx######x').first.delete`

1. List all of the **profile** objects.  Find the pid for the user being deleted and delete the profile record:<br />Example: `Profile.where(pid:"sufia:ns064625v").first.delete`

1. Finally, delete the user's **user** record:<br />Example: `User.where(email: 'user@example.com').first.delete`