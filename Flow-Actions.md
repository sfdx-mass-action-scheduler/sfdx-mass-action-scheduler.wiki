[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Flows

---

Use Flow Builder to declaratively automate your business logic.

![Choose Action Flow](images/actions-choose-flow-or-process.png)

> Note, Process Builders and Flows are grouped together on the Choose Action step because the [REST API](https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_flow.htm) does not distinguish between them. Use a naming convention to help you distinguish your autolaunched flows from your invocable processes.

### Supported Types

* [Autolaunched flows](https://help.salesforce.com/articleView?id=flow_concepts_type.htm&type=5). Doesn’t require user interaction.

    ![screenshot](images/actions-flow-starts-autolaunched.png)

### Best Practices

* Activate your flows. Only active flows will be selectable.
* Use a naming convention to help you distinguish your autolaunched flows from your invocable processes. For example, adding the word "Flow" to the names of your flows (e.g. "My Account Flow") and the word "Process" to the names of your processes (e.g. "Account Process").
* Describe your flows in a way that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Automate Your Business Processes with Lightning Flow](https://trailhead.salesforce.com/en/content/learn/trails/automate_business_processes) (Trailhead)
* [Build Flows with Flow Builder](https://trailhead.salesforce.com/en/content/learn/trails/build-flows-with-flow-builder) (Trailhead)
* [Flows](https://help.salesforce.com/articleView?id=flow.htm&type=5) (documentation)
* [MVP Rakesh Gupta's Blog](https://automationchampion.com/)
* [MVP Jennifer Lee's Blog](https://jenwlee.wordpress.com/)
* [MVP David Litton's Blog](https://salesforcesidekick.com/)
* [UnofficialSF Blog](https://unofficialsf.com)
* [Automation Hour Webinars](https://www.youtube.com/channel/UCt4EKQTEwYubPF3-LxW2Bfg) (YouTube Channel)
* [Salesforce Automation](https://success.salesforce.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9300000001rzc) (Trailblazer Community)
* [Lightning Flow Discussions](https://success.salesforce.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9300000001omi) (Trailblazer Community)