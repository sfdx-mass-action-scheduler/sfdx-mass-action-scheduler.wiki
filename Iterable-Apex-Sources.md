[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources) >
Iterable Apex

---

Apex classes that implement `Iterable<Map<String, Object>>` are an advanced technique that give you full control over what the source data is.
For example, if you need to make multiple SOQL queries, apply complex data filtering, or retrieve data from an external web service with http callouts.

![Choose Iterable Apex Source](images/sources-choose-iterable-apex.png)

### Data Limits

* Up to 50 million records.

### Best Practices

* Use an appropriate [sharing](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_keywords_sharing.htm) keyword (`with sharing` recommended) to ensure your code operates on the appropriate records available to the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration.
* The **key** of the map that your custom iterator returns is the "field name" available for mapping on the [Field Mapping](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) step.
* The **value** of the map that your custom iterator returns is the "field value" passed to your [target action](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) per any field mappings.

### Resources

* [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) (Trailhead)
* [Apex Custom Iterators](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_iterable.htm) (documentation)
* [How Does Apex Class Security Work?](https://help.salesforce.com/articleView?id=code_package_security.htm&type=5) (documentation)
* [Apex Basics and Database](https://trailhead.salesforce.com/en/content/learn/modules/apex_database) (Trailhead)
* [Quick Start: Apex](https://trailhead.salesforce.com/en/content/learn/projects/quickstart-apex) (Trailhead)
* [Build Apex Coding Skills](https://trailhead.salesforce.com/en/content/learn/trails/build-apex-coding-skills) (Trailhead)