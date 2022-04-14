[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources) >
List Views

---

List Views are easy to create and support simple filter criteria.

![Choose List View Source](images/sources-choose-list-view.png)

### Data Limits

* Up to 50 million records.

### Best Practices

* Ensure the objects, fields, and records you include are [shared](https://trailhead.salesforce.com/content/learn/modules/data_security) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else the records won't be processed.
* Ensure your list view is [shared](https://releasenotes.docs.salesforce.com/en-us/winter19/release-notes/rn_lex_share_lists.htm) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else there may be errors when the configuration runs.
* Name your list views something that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.

### Resources

* [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) (Trailhead)
* [Create and Customize List Views](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_list?trail_id=lex_admin_implementation) (Trailhead)
* [Customize Your Data View](https://help.salesforce.com/articleView?id=listviews_parent.htm&type=5) (documentation)