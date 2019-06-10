[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
Sources

---

Data Sources
------------

Identify the records you want to process with list views or tabular reports.

| Data Sources      | When to Use |
|-------------------|-------------|
| **List Views**    | Simple filters. For up to 50 million records. |
| **Reports**       | Complex filters like [Cross Filters](https://help.salesforce.com/articleView?id=reports_cross_filters_create.htm&type=5). For up to [~10 thousand records](https://github.com/douglascayers/sfdc-add-campaign-members-by-report/issues/17#issuecomment-332382142). |
| **SOQL**          | You know exactly what you want to query and don't want to create a list view or report. For up to 50 million records. |
| **Apex**          | Bring your own class that implements `Iterable<Map<String, Object>>` if your data is derived from multiple queries or you need to make http callouts to external web services or other custom logic. For up to 50 million records. |