## Challenge

Apex code referenced by scheduled jobs is [not updateable](https://help.salesforce.com/articleView?id=000004423&language=en_US&type=1). Therefore, to upgrade to version 1.6, the Mass Action scheduled jobs must be temporarily aborted before upgrading then rescheduled after upgrading.

## Solution

To do this, you can temporarily deactivate any Mass Action Configuration records whose Schedule Frequency is either **Scheduled** or **Custom** prior to attempting to install the new package version. After upgrading to version 1.6, you may reactivate your Mass Action Configuration records.

## Instructions

1. [Update the Mass Action Configuration records via a list view](https://youtu.be/aqgoskD8jbQ), or use a data loader, to change the `Mass_Action_Configuration__c.Active__c` field to `false` (unchecked). Deactivating configuration records automatically aborts its scheduled job.

2. [Install the managed package](https://github.com/douglascayers/sfdx-mass-action-scheduler#packaged-release-history) to upgrade to version 1.6.

3. [Update the Mass Action Configuration records via a list view](https://youtu.be/aqgoskD8jbQ), or use a data loader, to change the `Mass_Action_Configuration__c.Active__c` field to `true` (checked). Activating configuration records automatically reschedules its job.

## Final Comments

Attempting to upgrade the Mass Action Scheduler app without first deactivating your configuration records may receive the error `This schedulable class has jobs pending or in progress`, preventing the upgrade.

I apologize for this inconvenience, and please note that the 1.6 version introduces a [design pattern](https://salesforce.stackexchange.com/questions/24446/how-to-deploy-apex-classes-that-are-scheduled) that will prevent this issue during app upgrades in the future.