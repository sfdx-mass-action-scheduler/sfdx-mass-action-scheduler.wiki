[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources) >
SOQL

---

SOQL queries are an advanced technique to search for specific records.
Queries can be helpful when you don't want to deal with the overhead of creating a list view or a report,
or the data you want to get isn't supported by list views or reports.

![Choose SOQL Source](images/sources-choose-soql.png)

### Data Limits

* Up to 50 million records.

### Best Practices

* Ensure the objects, fields, and records you query are [shared](https://trailhead.salesforce.com/content/learn/modules/data_security) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else the records won't be processed.
* Include an `ORDER BY` clause that uniquely orders each record.
* Alias Aggregate Functions.
  * [Aggregate functions](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_agg_functions.htm) like `COUNT`, `MIN`, `MAX`, `AVG`, `SUM` and others must be [aliased](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_groupby_alias.htm) to be selectable in the [Field Mappings](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) step.
  * For example, consider the query `SELECT COUNT(Id) RecordCount, Type FROM Account GROUP BY Type`. Without the `RecordCount` alias then only the `Type` field would be available on the Field Mappings step.

### Resources

* [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) (Trailhead)
* [Write SOQL Queries](https://trailhead.salesforce.com/en/content/learn/modules/apex_database/apex_database_soql) (Trailhead)
* [Salesforce Object Query Language](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql.htm) (documentation)
* [SOQL Aggregate Functions](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_agg_functions.htm) (documentation)
* [Using Aliases with `GROUP BY`](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_groupby_alias.htm) (documentation)