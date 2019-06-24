[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
Actions

---

⚙️ When editing a Mass Action Configuration record, the **Choose Action** step lets you identify the action you want to execute.

![Choose action](images/actions-choose-action.png)

## Choose an Action

| Actions | Supported Types |
|---------|-----------------|
| [**Process Builder**][action-process-builder] | Processes that start when [invoked by another process](https://help.salesforce.com/articleView?id=process_start.htm), not when a record is created or updated. |
| [**Flows**][action-flows]                     | Autolaunched flows. Flows that [don't require user interaction](https://help.salesforce.com/articleView?id=vpm_admin_flow_type.htm). No screen elements. |
| [**Quick Actions**][action-quick-actions]     | Create a Record, Update a Record, and Log a Call types. |
| [**Email Alerts**][action-email-alerts]       | All |
| [**Workflow Rules**][action-workflow-rules]   | Active rules. |
| [**Invocable Apex**][action-invocable-apex]   | Classes annotated with [@InvocableMethod](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableMethod.htm). |
| [**Anonymous Apex**][action-anonymous-apex]   | [Anonymous blocks](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_anonymous_block.htm).

<!-- REFERENCE LINKS -->

[action-process-builder]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Process-Builder-Actions
[action-flows]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Flow-Actions
[action-quick-actions]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Quick-Action-Actions
[action-email-alerts]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Email-Alert-Actions
[action-workflow-rules]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Workflow-Rule-Actions
[action-invocable-apex]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Invocable-Apex-Actions
[action-anonymous-apex]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Anonymous-Apex-Actions