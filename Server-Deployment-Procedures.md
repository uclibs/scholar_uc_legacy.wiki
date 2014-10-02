### Dev server
1. On libhyddwl2, put passenger in maintenance mode.
1. Deploy from Bamboo
    1. Visit https://eai.uc.edu/bamboo and log in
    1. Click on the **Ruby-Curate** plan.
    1. Select the **develop** branch from the drop-down
    1. You should see a list of the most recent builds
    1. Click on **Deployments**
    1. Click the cloud icon in the **Actions** column on the far right of the page.
    1. Click **Create new release** and choose develop for the Plan Branch and select the build you want to use.
    1. Click the **Start Deployment** button
    1. When the deployment is finished, check the log for errors.
1. On libhyddwl2, take passenger out of maintenance mode.
1. Visit https://scholar-dev.uc.edu to verify the site is up.
