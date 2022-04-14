[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Quick Actions

---

Quick Actions are a simple way to create or update records without using Data Loader.

![Choose list view](images/actions-choose-quick-action.png)

### Supported Types

* Create a Record
* Update a Record
* Log a Call

### Best Practices

* Add fields to the action's page layout to make the field available for input on the [Field Mappings](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) step of the Mass Action Configuration wizard.

    ![screenshot](images/actions-quick-action-page-layout.png)

* Use [predefined values](https://help.salesforce.com/articleView?id=predefined_field_values.htm&type=5) to assign values to fields. This can be used with or instead of [Field Mappings](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) defined on the Mass Action Configuration record.

    ![screenshot](images/actions-quick-action-predefined-values.png)

* Name or describe your quick action something that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Empower Your Users with Quick Actions](https://trailhead.salesforce.com/en/content/learn/modules/lex_customization/lex_customization_actions) (Trailhead)
* [Quick Actions](https://help.salesforce.com/articleView?id=actions_overview.htm&type=5) (documentation)
* [Object-Specific Actions](https://help.salesforce.com/articleView?id=actions_overview_object_specific.htm&type=5) (documentation)
* [Create Object-Specific Quick Actions](https://help.salesforce.com/articleView?id=creating_object_specific_actions.htm&type=5) (documentation)
* [Set Predefined Field Values for Quick Action Fields](https://help.salesforce.com/articleView?id=predefined_field_values.htm&type=5) (documentation)
* [Quick Action Considerations](https://help.salesforce.com/articleView?id=actions_considerations.htm&type=5) (documentation)