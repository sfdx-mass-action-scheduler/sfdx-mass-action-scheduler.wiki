[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Process Builder

---

Use Process Builder to declaratively automate your business logic.

![Choose Action Flow](images/actions-choose-flow-or-process.png)

> Note, Process Builders and Flows are grouped together on the Choose Action step because the [REST API](https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_flow.htm) does not distinguish between them. Use a naming convention to help you distinguish your autolaunched flows from your invocable processes.

### Supported Types

* Processes that start when [invoked by another process](https://help.salesforce.com/articleView?id=process_start.htm&type=0).

    ![screenshot](images/actions-process-starts-when-invoked.png)

### Best Practices

* Activate your processes. Only active processes will be selectable.
* Use a naming convention to help you distinguish your autolaunched flows from your invocable processes. For example, adding the word "Flow" to the names of your flows (e.g. "My Account Flow") and the word "Process" to the names of your processes (e.g. "Account Process").
* Describe your processes in a way that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Quick Start: Process Builder](https://trailhead.salesforce.com/en/content/learn/projects/quickstart-process-builder) (Trailhead)
* [Build an Automated Workshop Management System](https://trailhead.salesforce.com/en/content/learn/projects/workshop_mgmt) (Trailhead)
* [Lightning Process Builder](https://help.salesforce.com/articleView?id=process_overview.htm&type=5) (documentation)
* [MVP Rakesh Gupta's Blog](https://automationchampion.com/)
* [MVP Jennifer Lee's Blog](https://jenwlee.wordpress.com/)
* [Automation Hour Webinars](https://www.youtube.com/channel/UCt4EKQTEwYubPF3-LxW2Bfg) (YouTube Channel)
* [Salesforce Automation](https://success.salesforce.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9300000001rzc) (Trailblazer Community)
* [Salesforce Process Builder](https://success.salesforce.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9300000009OEk) (Trailblazer Community)