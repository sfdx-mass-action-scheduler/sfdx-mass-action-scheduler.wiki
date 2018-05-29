# Topics

* [Quick Edit Page Layout](#quick-edit-page-layout)
* [Mass Action Configuration Unique Names](#mass-action-configuration-unique-names)

## Quick Edit Page Layout

The 1.6 release introduces new fields you may want available on the **Quick Edit** action form, such as the Mass Action Configuration Unique Name and Description fields. However, [page layouts are not upgradeable by managed packages](https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packagingGuide/packaging_packageable_components.htm) to avoid upgrades overwriting any changes you may have made yourself. If you would like to customize the **Quick Edit** action form, please see the wiki page [How to Customize the Quick Edit Page Layout](https://github.com/douglascayers/sfdx-mass-action-scheduler/wiki/How-to-Customize-the-Quick-Edit-Page-Layout).

## Mass Action Configuration Unique Names

The 1.6 release introduces a new text field `Mass Action Configuration Unique Name`. Its purpose is very much the same as any unique/developer name field on Salesforce metadata records. A way to uniquely identify the record without hardcoding the ID because IDs are different from one Salesforce environment to another. This makes it more convenient when, for example, you use Process Builder to run a configuration on-demand with the Apex Action **Run Mass Action** because you can specify the unique name rather than the record ID.

When installing the managed package, a post install Apex class is ran to automatically populate the new
`Mass_Action_Configuration__c.DeveloperName__c` field with a unique value based on the record's name
by replacing whitespace with an underscore (e.g. "My Config" becomes "My_Config"). If two or more records
would cause duplicate unique names, then the code appends a random four letter suffix to make the developer name unique (e.g. "My_Config_AYNE"). If there is any error trying to update the records, then the post install script will not populate the new developer name field for the records that error and you will be prompted to specify your own unique name the next time you save the record on the Configuration page.