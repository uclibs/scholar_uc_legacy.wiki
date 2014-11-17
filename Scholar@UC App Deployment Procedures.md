### Dev server
1. Visit https://eai.uc.edu/bamboo and log in
1. Click on the **Ruby-Curate** plan.
1. Select the **develop** branch from the drop-down.  You should see a list of the most recent builds
1. Click on **Deployments**
1. Click the cloud icon in the **Actions** column on the far right of the page.
1. Click **Create new release** and choose **develop** for the Plan Branch and select the build you want to use.
1. Click the **Start Deployment** button
1. When the deployment is finished, check the log for errors.
1. Visit https://scholar-dev.uc.edu to verify the site is up.

### QA server
1. Visit https://eai.uc.edu/bamboo and log in
1. Click on the **Ruby-Curate** plan.
1. Select the **release** branch from the drop-down. You should see a list of the most recent builds
1. Click on **Deployments**
1. Click the cloud icon in the **Actions** column on the far right of the page.
1. Click **Create new release** and choose **release** for the Plan Branch and select the build you want to use.
1. Click the **Start Deployment** button
1. When the deployment is finished, check the log for errors.
1. Visit https://scholar-qa.uc.edu to verify the site is up.

### Production server
1. Review Risk Matrix : https://scholar.uc.edu/concern/generic_files/bv73c043w
1. If a Hailstorm request is needed, allow 7 days for review before setting deployment date.
2. Visit Hailstorm and request scan: https://uc.teamdynamix.com/TDClient/Requests/ServiceDet?ID=5368
1. Once you have decided on a date and time for deployment, update [Risk Log](https://github.com/uclibs/scholar_uc/wiki/Risk-Assessment-Log) and submit a Change Request Form.
2. Visit UCIT Change Request:  https://uc.teamdynamix.com/TDClient/Requests/ServiceDet?ID=5368
1. Visit https://eai.uc.edu/bamboo and log in
1. Click on the **Ruby-Curate** plan.
1. Select the **master** branch from the drop-down. You should see a list of the most recent builds
1. Click on **Deployments**
1. Click the cloud icon in the **Actions** column on the far right of the page.
1. Click **Create new release** and choose **master** for the Plan Branch and select the build you want to use.
1. Click the **Start Deployment** button
1. When the deployment is finished, check the log for errors.
1. Visit https://scholar.uc.edu to verify the site is up.