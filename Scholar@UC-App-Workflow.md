1. Clone the repo and checkout the curate_uc sandbox branch.<br />`git clone git@github.com:uclibs/curate_uc.git; checkout sandbox`

1. Make your changes.

1. Commit changes to local Git repo.

1. If updates have been made to the Curate gem, edit Gemfile to point to latest commit.

1. Run spec tests locally.  Make sure they all pass. <br />`bundle exec rake spec`

1. Push changes to remote sandbox branch. <br />`git push origin sandbox`

1. Make sure Travis passes. https://travis-ci.org/uclibs/curate_uc

1. Tag a new release in Git <br />ex. `git tag -a v1.4 -m 'my version 1.4'`

1. Update the CHANGELOG.md with changes for this release

1. On the sandbox server, pull down updates and test.

1. Merge `sandbox` branch into `develop` branch

1. [Deploy to dev server] (Scholar@UC-App-Deployment-Procedures)