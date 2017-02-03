In certain situations, it may become necessary to completely wipe your dev environment. In scholar 2, we simply cleaned jetty, however with scholar 3 we have two separate wrappers for solr and fedora, and they need to be cleaned out manually.

# The "easy" way
The standard way to do this is simply by appending `clean` to the end of either command, so that:
    solr_wrapper -d solr/config/ --collection_name hydra-development

Becomes:
    solr_wrapper -d solr/config/ --collection_name hydra-development clean

And:
    fcrepo_wrapper -p 8984

Becomes:
    fcrepo_wrapper -p 8984 clean

# The manual way:
At times, it seems that running these commands are insufficient. At the moment, the common way to tell if you need to manually clean solr/fedora is if you're running into a `Sufia::PermissionTemplate` error when trying to create objects, whether it be a work or something else.