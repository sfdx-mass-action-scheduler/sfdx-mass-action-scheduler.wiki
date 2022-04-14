[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources) >
Reports

---

Reports are powerful and support complex filter criteria like [Cross Filters](https://help.salesforce.com/articleView?id=reports_cross_filters_create.htm).

![Choose Report Source](images/sources-choose-report.png)

### Data Limits

* Up to 10 thousand records and the report must be in [Tabular](https://help.salesforce.com/articleView?id=reports_changing_format.htm&type=5) format.
* A report that returns more than 10,000 records will eventually fail to process the records with a governor limit error `Too many query rows: 50001`. This is a [known limitation](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues/53) with the Salesforce REST API.
* For higher data limits, use a different [data source](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources).

### Best Practices

* Ensure the objects, fields, and records you include are [shared](https://trailhead.salesforce.com/content/learn/modules/data_security) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else the records won't be processed.
* Ensure your report is [saved in a custom folder and shared](https://help.salesforce.com/articleView?id=analytics_sharing.htm&type=5) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else there may be errors when the configuration runs.
* Name your reports something that lets other users know they're being used with Mass Action Scheduler so that they (and your future self) are less likely to change or delete them without considering the impact.
* Include a field that serves as a unique identifier for each row in the report, such as the record's `Id` field.

### Resources

* [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) (Trailhead)
* [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards?trail_id=lex_admin_implementation) (Trailhead)
* [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers?trail_id=learn-admin-essentials) (Trailhead)
* [Report Formats](https://help.salesforce.com/articleView?id=reports_changing_format.htm&type=5) (documentation)
* [Report and Dashboard Folders](https://help.salesforce.com/articleView?id=analytics_sharing.htm&type=5) (documentation)