[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Actions) >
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

* Name or describe your workflow rules and workflow actions something that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Workflow Rules](https://help.salesforce.com/articleView?id=customize_wf.htm&type=5) (documentation)