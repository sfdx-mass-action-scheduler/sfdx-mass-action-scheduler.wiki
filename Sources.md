[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
Sources

---

🔍 When editing a Mass Action Configuration record, the **Choose Source** step lets you identify the records you want to process.

![Choose source](images/sources-choose-source.png)

## Choose a Data Source

| Source Type | When to Use |
|-------------|-------------|
| [**List Views**][source-list-views] | Simple filters. Up to 50 million records. |
| [**Reports**][source-reports]       | Complex filters. Up to 10 thousand records. |
| [**SOQL**][source-soql]             | You know exactly what you want to query and don't want to create a list view or report. Up to 50 million records. |
| [**Apex**][source-apex]             | Bring your own class that implements `Iterable<Map<String, Object>>` if your data is derived from multiple queries or you need to make http callouts to external web services or other custom logic. Up to 50 million records. |

## What if my action doesn't require a data source?

Sometimes you just want to call a flow or execute apex on a schedule and you don't need any data inputs from a list view, report, etc. However, Mass Action Scheduler requires a data source. A workaround is to use a data source that always returns exactly one record and so your action will be executed exactly once on your desired [schedule](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Scheduling).

For example, use a [SOQL](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/SOQL-Sources) source with the query `SELECT Id FROM Organization LIMIT 1`. The [Organization](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_organization.htm) object will have one row in it representing your Salesforce org.

<!-- REFERENCE LINKS -->

[source-list-views]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/List-View-Sources
[source-reports]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Report-Sources
[source-soql]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/SOQL-Sources
[source-apex]: https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Iterable-Apex-Sources