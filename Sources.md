[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
Sources

---

🔍 When editing a Mass Action Configuration record, the **Choose Source** step lets you identify the records you want to process.

![Choose source](images/sources-choose-source.png)

## Choose a Data Source

| Source Type | When to Use |
|-------------|-------------|
| [**List Views**][source-list-views] | <p>Simple filters.</p> <p>Up to 50 million records.</p> |
| [**Reports**][source-reports]       | <p>Complex filters, such as cross-object filters.</p> <p>Up to 10 thousand records.</p> |
| [**SOQL**][source-soql]             | <p>You know exactly what you want to query.</p> <p>You don't want to create a list view or report.<p> <p>Up to 50 million records.</p> |
| [**Apex**][source-apex]             | <p>Bring your own class that implements `Iterable<Map<String, Object>>`.</p> <p>Handy if your data is derived from multiple queries or you need to make http callouts to external web services or other custom logic.</p> <p>Up to 50 million records.</p> |

## What if my action doesn't require a data source?

Sometimes you just want to run an action on a schedule and you don't need any data inputs from a list view, report, etc. However, Mass Action Scheduler requires a data source. A workaround is to use a data source, such as [SOQL](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/SOQL-Sources), that always returns exactly one record, such as the query `SELECT Id FROM Organization LIMIT 1`, and so your action will be executed exactly once on your desired [schedule](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Scheduling).

<!-- REFERENCE LINKS -->

[source-list-views]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/List-View-Sources
[source-reports]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Report-Sources
[source-soql]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/SOQL-Sources
[source-apex]: https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Iterable-Apex-Sources