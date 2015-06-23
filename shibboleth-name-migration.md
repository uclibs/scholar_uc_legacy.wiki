# Issues:

* Modify shibbloleth changes to handle firstname and last name in registrations
    * Glen is on it!
* Pulling the migration from curate_fork into Scholar_uc
    * `db/migrate/20150423153556_add_family_name_and_given_name_to_user.rb`
* File overrides - Scholar_uc vs curate_fork
    * `app/models/account.rb`
    * `app/views/registrations/_form_attributes.html.erb`
* What do we need to do to change a regular account to a shibbolized account?
    * Set `provider` to `'shibboleth'`
    * Set `uid` to the user's email address
* How to best edit the name?
    * Manually
* How to best edit work/file access? (if the email address changes)
    * Might need to manually touch all files to re-set editors

