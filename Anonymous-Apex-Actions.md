[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Anonymous Apex

---

Execute Apex code without deploying it to the org.

![Choose Anonymous Apex Action](images/actions-choose-anon-apex.png)

### Code Syntax

For anonymous blocks, your script must include the following method definition, which will be passed a list of maps that represent the current batch of source records.
Each execution of your script occurs in its own transaction.

```java
void execute( List<Map<String, Object>> sourceRecordsBatch ) {
    // your logic here
}
```

[Invocable Apex](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Invocable-Apex-Actions) and Anonymous Apex actions are invoked once per batch of [source records](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources),
just like the execute method of a [Batchable Class](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_batch_interface.htm) or a [Bulk Trigger](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_bulk.htm).
However, unlike batchable or trigger code, no state is preserved within the script between executions.
Though you may choose to manage and preserve state yourself between executions via DML to records or custom settings.

### Code Limits

The SOAP API supports Apex scripts up to 32,000 bytes. Scripts larger than that fail with a "Script too large" exception.

To make the source data available to your script, it is inlined into your script. The JSON serialization of the [source records](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources) counts towards the 32,000 byte limit.

If you receive the "Script too large" exception, you can:
  - Reduce the Batch Size on the Mass Action Configuration record
  - Reduce the amount of anonymous Apex code in your script
  - Move parts or all of your anonymous Apex code to deployed classes in the org

### Best Practices

* The [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Specify-the-Running-User-via-Named-Credentials) should have the [Author Apex](https://help.salesforce.com/articleView?id=000335280&language=en_US&type=1&mode=1) permission.
* To mitigate the "Script too large" limits, avoid long text area fields in your [data sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources).

### Resources

* [Apex Basics & Database](https://trailhead.salesforce.com/en/content/learn/modules/apex_database) (Trailhead)
* [Build Apex Coding Skills](https://trailhead.salesforce.com/en/content/learn/trails/build-apex-coding-skills) (Trailhead)
* [Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dev_guide.htm) (documentation)
* [Anonymous Blocks](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_anonymous_block.htm) (documentation)
