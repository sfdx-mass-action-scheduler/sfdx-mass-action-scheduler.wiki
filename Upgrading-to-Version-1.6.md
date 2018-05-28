# Topics

* [Required Actions By You](#required-actions-by-you)
* [For Your Information](#for-your-information)

# Required Actions By You

## Context

Apex code referenced by scheduled jobs is [not updateable](https://help.salesforce.com/articleView?id=000004423&language=en_US&type=1). Therefore, to upgrade to version 1.6, the Mass Action scheduled jobs must be temporarily aborted before upgrading then rescheduled after upgrading.

## Solution

To do this, you can temporarily deactivate any Mass Action Configuration records whose Schedule Frequency is either **Scheduled** or **Custom** prior to attempting to install the new package version. After upgrading to version 1.6, you may reactivate your Mass Action Configuration records.

## Instructions

1. [Update the Mass Action Configuration records via a list view](https://youtu.be/aqgoskD8jbQ), or use a data loader, to change the `Mass_Action_Configuration__c.Active__c` field to `false` (unchecked). Deactivating configuration records automatically aborts its scheduled job.

2. [Install the managed package](https://github.com/douglascayers/sfdx-mass-action-scheduler#packaged-release-history) to upgrade to version 1.6.

3. [Update the Mass Action Configuration records via a list view](https://youtu.be/aqgoskD8jbQ), or use a data loader, to change the `Mass_Action_Configuration__c.Active__c` field to `true` (checked). Activating configuration records automatically reschedules its job.

## Comments

Attempting to upgrade the Mass Action Scheduler app without first deactivating your configuration records may receive the error `This schedulable class has jobs pending or in progress`, preventing the upgrade.

I apologize for this inconvenience, and please note that the 1.6 version introduces a [design pattern](https://salesforce.stackexchange.com/questions/24446/how-to-deploy-apex-classes-that-are-scheduled) that will prevent this issue during app upgrades in the future.

# For Your Information

## Mass Action Configuration Unique Names

The 1.6 release introduces a new text field `Mass Action Configuration Unique Name`. Its purpose is very much the same as any unique/developer name field on Salesforce metadata records. A way to uniquely identify the record without hardcoding the ID because IDs are different from one Salesforce environment to another.

When installing the managed package, a post install Apex class is ran to automatically populate the new
`Mass_Action_Configuration__c.DeveloperName__c` field with a unique value based on the record's name
by replacing whitespace with an underscore (e.g. "My Config" becomes "My_Config"). If two or more records
would cause duplicate unique names, then the code appends a random four letter suffix to make the developer name unique (e.g. "My_Config_AYNE"). If there is any error trying to update the records, then the post install script will not populate the new developer name field for the records that error and you will be prompted to specify your own unique name the next time you save the record on the Configuration page.