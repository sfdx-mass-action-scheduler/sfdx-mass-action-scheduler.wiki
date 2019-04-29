[Package Release History](https://github.com/douglascayers/sfdx-mass-action-scheduler#packaged-release-history) > [Release Notes](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Release-Notes) > Upgrading to Release 2.2

---

# Topics

* [Check Deployment Settings before upgrading](#check-deployment-settings-before-upgrading)
* [New Apex Action: Anonymous Block](#new-apex-action-anonymous-block)
* [Get notified when new releases are available](#get-notified-when-new-releases-are-available)


## Check Deployment Settings Before Upgrading

Before upgrading, if you have actively scheduled configurations then you may need to enable the Deployment Setting to [allow deployments of components when corresponding Apex jobs are pending or in progress](http://releasenotes.docs.salesforce.com/en-us/winter15/release-notes/rn_deploy_with_jobs.htm). It's also recommended to upgrade during a time when no configurations are running to reduce risk of job failures during the upgrade.

![image](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/deployment-settings-active-jobs.png)

## New Apex Action: Anonymous Block

Closes [#76](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/issues/76)

In prior releases, your target actions had to be something that you had already created in your org. Such as a process, a flow, a workflow rule, a quick action, an email alert, or an invocable apex class. In Release 2.2, you can now execute anonymous apex -- run your own logic without having to pre-create the action to execute in your org.

![screen shot](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/blob/2.2/images/choose-action-apex-anon.png)

Mass Action Scheduler supports two kinds of Apex actions:
1. Classes annotated with [@InvocableMethod](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableMethod.htm)
2. [Anonymous Blocks](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_anonymous_block.htm)

For anonymous blocks, your script must include the following method definition, which will be passed the current batch of source records. Each execution of your script occurs in its own transaction.

```apex
void execute( List<Map<String, Object>> sourceRecordsBatch ) {
    // your logic here
}
```

Apex classes and anonymous blocks are invoked once per batch of source records, just like the `execute` method of a [Batchable Class](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_batch_interface.htm) or a [Bulk Trigger](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_bulk.htm). However, unlike batchable or trigger code, no state is preserved within the script between executions. Though you may choose to manage and preserve state yourself between executions via DML to records or custom settings.

To use Apex actions, ensure the "Target Type" picklist of the "Mass Action Configuration" object has a picklist option with label and value of "Apex".

1. From Setup, click **Object Manager** then click **Mass Action Configuration**.
2. Click **Fields & Relationships** then click **Target Type**.
3. In the Values section, if `Apex` is not an option then click **New**, type `Apex`, then click **Save**.

## Get Notified When New Releases Are Available

Closes [#33](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/issues/33)

The Mass Action Configuration page now checks to see if there is a newer version of the app available. If yes, then you see a message that says, "A new version is available. You're on version X. Upgrade to version Y."

![screen shot](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/blob/master/images/upgrade-package-version.png)

To be immediately notified of new releases by email, set your GitHub "Watching" preference for this repository to either [Releases Only](https://help.github.com/en/articles/watching-and-unwatching-releases-for-a-repository) or [Watching](https://help.github.com/en/articles/watching-and-unwatching-repositories). The **Release Only** option will send you an email when I publish a new release on GitHub. The **Watching** option notifies you of activity on issues, such as bug reports and enhancement requests, too.

![screen shot](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/blob/master/images/github-watch-releases-only.png)