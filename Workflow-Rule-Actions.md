[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Workflow Rules

---

Automate workflow rules to run on your schedule, not only when records are created or updated.

![Choose Workflow Rules Action](images/actions-choose-workflow-rules.png)

### Supported Types

* Active rules

### Evaluation Criteria vs. Rule Criteria

<b>Evaluation Criteria</b>, what normally determines when a Workflow Rule fires --
when a record is created, every time a record is updated, or only when a record is updated to subsequently meet the rule criteria --
is ignored by Mass Action Scheduler. This is because your are explicitly scheduling when the Workflow Rules fire.

<b>Rule Criteria</b> comes into play once a Workflow Rule does fire.
The rule criteria determines whether or not the immediate or time-dependent workflow actions will also fire.
A record that does not meet a workflow's rule criteria is ignored and so the rule's actions won't fire for that record either.

![Workflow Rule Criteria](images/actions-choose-workflow-rules-criteria.png)

### Best Practices

* If you have multiple active workflow rules whose rule criteria match your source records but you only want a subset of those workflow rules to fire, then you will need to either deactivate the unwanted rules or modify the desired rules criteria. The [Salesforce API](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_process_rules.htm) does not support running specific workflow rules, which is why Mass Action Scheduler doesn't provide the option to choose specific rules.
* Name or describe your workflow rules and workflow actions something that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Workflow Rules](https://help.salesforce.com/articleView?id=customize_wf.htm&type=5) (documentation)
* [Set the Criteria for Your Workflow Rule](https://help.salesforce.com/articleView?id=workflow_rules_define.htm&type=5) (documentation)
* [Considerations for Automated Actions](https://help.salesforce.com/articleView?id=customize_automatedactions_considerations.htm&type=5) (documentation)