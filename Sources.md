[Home](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Home) >
Sources

---

🔍 Identify the records you want to process.

![Choose source](images/sources-choose-source.png)


| Data Sources      | When to Use |
|-------------------|-------------|
| **List Views**    | Simple filters. For up to 50 million records. |
| **Reports**       | Complex filters like [Cross Filters](https://help.salesforce.com/articleView?id=reports_cross_filters_create.htm&type=5). For up to [~10 thousand records](https://github.com/douglascayers/sfdc-add-campaign-members-by-report/issues/17#issuecomment-332382142). |
| **SOQL**          | You know exactly what you want to query and don't want to create a list view or report. For up to 50 million records. |
| **Apex**          | Bring your own class that implements `Iterable<Map<String, Object>>` if your data is derived from multiple queries or you need to make http callouts to external web services or other custom logic. For up to 50 million records. |


Select the source of the records you want to process.

List Views are easy to create and support simple filter criteria. Learn how to create list views with the Create and Customize List Views unit on Trailhead.

Reports are powerful and support complex filter criteria like Cross Filters. Learn how to create reports with the Reports & Dashboards for Lightning Experience module on Trailhead.

SOQL queries are an advanced technique to search for specific records. Simple queries can be helpful when you don't want to deal with the overhead of creating a list view or a report. Learn how to write SOQL queries with the Write SOQL Queries unit on Trailhead.

Apex classes that implement Iterable<Map<String, Object>> are an advanced technique that give you full control over what the source data is. For example, if you need to make multiple SOQL queries, apply complex data filtering, or retrieve data from an external web service with http callouts. Learn how to develop custom iterators with the Apex Developer Guide.