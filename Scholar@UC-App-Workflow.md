1. Clone the repo and checkout the curate_uc sandbox branch.<br />`git clone git@github.com:uclibs/curate_uc.git; checkout sandbox`

1. Create a new feature branch based on the **sandbox** branch<br />`git checkout sandbox`<br />`git pull`<br />`git checkout -b feature/#issuenum-branch-name`

1. Make your changes.

1. Commit changes to local Git repo.

1. If updates have been made to the Curate gem, edit Gemfile to point to latest commit.

1. Run spec tests locally.  Make sure they all pass. <br />`bundle exec rake spec`

1. Push changes to remote sandbox branch. <br />`git push origin sandbox`

1. Make sure Travis passes. https://travis-ci.org/uclibs/curate_uc

1. Open a pull request - merge the feature branch into the **sandbox** branch

1. Edit the Gemfile to point the latest version of the curate_fork gem

1. Update the **CHANGELOG.md** with changes for this release

1. On the sandbox server (Larry), pull down latest changes and test.

1. Merge the **sandbox** branch into the **develop** branch

1. [Deploy to dev server] (Scholar@UC-App-Deployment-Procedures)

1. Merge the **sandbox** branch into the **realease** branch

1. [Deploy to QA server] (Scholar@UC-App-Deployment-Procedures)

1. Run through the [test script] (Scholar@UC-Test-Script) on the QA server

1. Merge the **sandbox** branch into the **master** branch

1. In the master branch, tag a new release in Git <br />ex. `git tag -a v1.4 -m 'my version 1.4'`

1. Push the tag to the remote<br />`git push --tags`

1. [Deploy to production server] (Scholar@UC-App-Deployment-Procedures)

1. Close the resolved issues

1. Delete the merged feature branches