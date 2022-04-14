[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
Field Mappings

---

Map source fields as inputs to the target action.

![Field Mappings](images/field-mappings-choose-fields.png)

### Don't see the Source Field you're looking for?

* Confirm the field is included in your [data source](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources).
* Ensure that your user has [read object and field permissions](https://trailhead.salesforce.com/content/learn/modules/data_security?trail_id=security).
* If using a Named Credential, ensure that user also has appropriate object and field permissions.
* If using SOQL, alias the aggregate functions. Aggregate functions like `COUNT`, `MIN`, `MAX`, `AVG`, `SUM` and others must be [aliased](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_groupby_alias.htm) to be selectable in the Field Mappings step. For example, consider the query `SELECT COUNT(Id) RecordCount, Type FROM Account GROUP BY Type`. Without the **RecordCount** alias then only the **Type** field would be available on the Field Mappings step.
* If using SOQL, child relationship queries are not shown in the Field Mappings step. For example, consider the query `SELECT Id, Name, ( SELECT FirstName FROM Contacts ) FROM Account`. The child relationship query `SELECT FirstName FROM Contacts` is ignored. Therefore, and for performance, do not use child relationship queries in your `SELECT` statement.

### Don't see the Target Field you're looking for?

* For Flows, ensure the variable's [Availability Outside the Flow](https://help.salesforce.com/articleView?id=flow_ref_resources_variable.htm) has **Available for input** selected.
* For Quick Actions, ensure the field is on the [action's layout](https://help.salesforce.com/articleView?id=action_layout_editor_about.htm).
* For Invocable Apex, ensure the class variable has the [@InvocableVariable](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableVariable.htm) annotation.
* For Anonymous Apex, the field mappings step is not used. Instead, your script handles all field mapping and logic within its `execute` method.
