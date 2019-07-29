[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Actions) >
Workflow Rules

---

Automate workflow rules to run on your schedule, not only when records are created or updated.

![Choose Workflow Rules Action](images/actions-choose-workflow-rules.png)

### Supported Types

* Active rules

### Evaluation Criteria vs. Rule Criteria

<b>Evaluation Criteria</b>, what normally determines when a Workflow Rule fires for a record --
when a record is created, every time it's updated, or only when it's updated to subsequently meet the rule criteria --
is ignored by Mass Action Scheduler. This is because your are explicitly scheduling that the Workflow Rules fire.

When a Workflow Rule does fire, the <b>Rule Criteria</b> determines whether or not the immediate or time-dependent workflow actions will also fire.
A record that does not meet a workflow's rule criteria is ignored.

![Workflow Rule Criteria](images/actions-choose-workflow-rules-criteria.png)

### Best Practices

*

### Resources

* [Workflow Rules](https://help.salesforce.com/articleView?id=customize_wf.htm&type=5) (documentation)