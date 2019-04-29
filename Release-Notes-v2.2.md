[Package Release History](https://github.com/douglascayers/sfdx-mass-action-scheduler#packaged-release-history) > [Release Notes](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Release-Notes) > Upgrading to Release 2.2

---

# Topics

* [Check Deployment Settings before upgrading](#check-deployment-settings-before-upgrading)


## Check Deployment Settings Before Upgrading

Before upgrading, if you have actively scheduled configurations then you may need to enable the Deployment Setting to [allow deployments of components when corresponding Apex jobs are pending or in progress](http://releasenotes.docs.salesforce.com/en-us/winter15/release-notes/rn_deploy_with_jobs.htm). It's also recommended to upgrade during a time when no configurations are running to reduce risk of job failures during the upgrade.

![image](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/deployment-settings-active-jobs.png)

## More coming soon!