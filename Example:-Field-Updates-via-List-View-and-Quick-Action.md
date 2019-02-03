[Home](../wiki) > [Examples](../wiki/Examples) > Field Updates via List View and Quick Action

---

Overview
--------

Ever needed to update fields on a few dozen or hundred or thousand records?

In the traditional approach you would use Data Loader to export the records, use spreadsheet program to change the field values, then use Data Loader to import the modified records.

Although functional, this requires you to physically export the data and the process must run on your computer and hope that your internet connection doesn't drop.

With Mass Action Scheduler you can perform field updates a number of different ways, without exporting or re-importing the data, and everything happens in Salesforce on the platform!

Instructions
------------

First, create a list view or report that identifies the source records you want to process. In this example I created a list view of contacts without a `Lead Source` value.

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-list-view.png)


Second, create an `Update Records` object-specific **Quick Action** for the object whose records you want to update. ([Trailhead](https://trailhead.salesforce.com/en/modules/lex_customization/units/lex_customization_actions))

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action.png)

For each field you want to apply an update to, either add it to the Quick Action's layout or add a pre-defined value.
If you add a field to the Quick Action's layout then you can map values from the source report or list view to that field.
* Note, you do not need to add the Quick Action to the object's page layout to use with Mass Action Scheduler

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action2.png)

Third, create a Mass Action Configuration record that ties the source and target action together with (optionally) schedule for how often to run this configuration.

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-source.png)

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-action.png)

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-mapping.png)

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-schedule.png)

After the action runs (e.g. manually by clicking the **Run** button or via the specified schedule) then confirm your contacts were updated accordingly.

![screen shot](https://raw.githubusercontent.com/douglascayers-org/sfdx-mass-action-scheduler/master/images/example-field-updates-quick-action-results.png)