[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
Actions

---

⚙️ When editing a Mass Action Configuration record, the **Choose Action** step lets you identify the action you want to execute.

![Choose action](images/actions-choose-action.png)

## Choose an Action

| Actions | Supported Types |
|---------|-----------------|
| [**Process Builder**][action-process-builder] | <p>Processes that start when [invoked by another process](https://help.salesforce.com/articleView?id=process_start.htm), not when a record is created or updated.</p> |
| [**Flows**][action-flows]                     | <p>Autolaunched flows.</p> <p>Flows that [don't require user interaction](https://help.salesforce.com/articleView?id=vpm_admin_flow_type.htm).</p> <p>No screen elements.</p> |
| [**Quick Actions**][action-quick-actions]     | <p>Create a Record, Update a Record, and Log a Call types.</p> |
| [**Email Alerts**][action-email-alerts]       | <p>All</p> |
| [**Workflow Rules**][action-workflow-rules]   | <p>Active rules.</p> |
| [**Invocable Apex**][action-invocable-apex]   | <p>Classes annotated with [@InvocableMethod](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableMethod.htm).</p> |
| [**Anonymous Apex**][action-anonymous-apex]   | <p>[Anonymous blocks](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_anonymous_block.htm).</p> |

<!-- REFERENCE LINKS -->

[action-process-builder]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Process-Builder-Actions
[action-flows]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Flow-Actions
[action-quick-actions]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Quick-Action-Actions
[action-email-alerts]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Email-Alert-Actions
[action-workflow-rules]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Workflow-Rule-Actions
[action-invocable-apex]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Invocable-Apex-Actions
[action-anonymous-apex]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Anonymous-Apex-Actions