[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Actions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Actions) >
Invocable Apex

---

Automate invoking Apex with invocable methods and variables.

![Choose Invocable Apex Action](images/actions-choose-invocable-apex.png)

### You Must Use Invocable Variables

A requirement of Mass Action Scheduler is, as discussed in [this conversation](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues/102),
that the argument to your `@InvocableMethod` must be a list of an Apex class that defines at least one `@InvocableVariable` property.

The `@InvocableVariable` properties should be primitives and their data types match the data types of the fields from your [data sources](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Sources)
if you want to use them on the [Field Mappings](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) step.

Mass Action Scheduler does not support SOBJECT data types as the list argument to `@InvocableMethod` or as the data type of `@InvocableVariable`.
See the following examples of incorrect and correct syntax of invocable Apex for use with Mass Action Scheduler.

A Workaround to these requirements is to have Mass Action Scheduler invoke a process or flow that in turn calls your invocable Apex.

#### Example (incorrect)

The following example is incorrect for Mass Action Scheduler because the invocable method accepts a list of sobjects
rather than a list of a custom Apex type that explicitly defines an `@InvocableVariable`.

```java
public with sharing class MyInvocableClass {

    @InvocableMethod(
        label = 'My Method Name'
        description = 'What this method does'
    )
    public static void myInvocableMethod( List<Account> accounts ) {
        ...
    }

}
```

#### Example (incorrect)

The following example is incorrect for Mass Action Scheduler because the invocable variables are not primitives.

```java
public with sharing class MyInvocableClass {

    @InvocableMethod(
        label = 'My Method Name'
        description = 'What this method does'
    )
    public static void myInvocableMethod( List<MyInputClass> inputs ) {
        ...
    }

    public class MyInputClass {

        @InvocableVariable(
            label = 'Account'
        )
        public Account acct; // MAS only supports primitive data types

        /* other invocable variables defined here */

    }

}
```

#### Example (correct)

The following example is correct for Mass Action Scheduler because the invocable variables are primitives.

```java
public with sharing class MyInvocableClass {

    @InvocableMethod(
        label = 'My Method Name'
        description = 'What this method does'
    )
    public static void myInvocableMethod( List<MyInputClass> inputs ) {
        ...
    }

    public class MyInputClass {

        @InvocableVariable(
            label = 'Account ID'
        )
        public ID accountId;

        /* other invocable variables defined here */

    }

}
```

### Best Practices

* Ensure your Apex class is [shared](https://help.salesforce.com/articleView?id=perm_sets_setting_apex_access.htm&type=5) with the [context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Frequently-Asked-Questions#what-user-do-the-actions-run-as) of the configuration else there may be errors when the configuration runs.
* Define an `@InvocableVariable` per field you want mappable on the [Field Mappings](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Field-Mappings) step.
* Provide a `label` and `description` in your `@InvocableMethod` and `@InvocableVariable` annotations to provide user-friendly text of the action and available inputs.

### Resources

* [Build an Automated Workshop Management System](https://trailhead.salesforce.com/en/content/learn/projects/workshop_mgmt) (Trailhead)
* [@InvocableMethod Annotation](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableMethod.htm) (documentation)
* [@InvocableVariable Annotation](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_InvocableVariable.htm) (documentation)
* [Code for Clicks: Invocable Apex for Process Builder and Flows](https://www.youtube.com/watch?v=FSqy1LWU9_o) (Video by [Shane McLaughlin](https://twitter.com/@mshanemc))