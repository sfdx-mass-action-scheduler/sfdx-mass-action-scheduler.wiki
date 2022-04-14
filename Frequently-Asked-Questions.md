[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Support](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Support) >
Frequently Asked Questions

---

> :bangbang: If troubleshooting an issue, make sure you've [upgraded to the latest version](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Release-Notes) to ensure you have the latest bug fixes.

* [What magic enables such awesomeness?!](#what-magic-enables-such-awesomeness)
* [Why do I see a warning about installing a "Non-Salesforce Application"?](#why-do-i-see-a-warning-about-installing-a-non-salesforce-application)
* [When would I use a Named Credential?](#when-would-i-use-a-named-credential)
* [What user do the actions run as?](#what-user-do-the-actions-run-as)
* [What to do when an admin user becomes inactive?](#what-to-do-when-an-admin-user-becomes-inactive)
* [How do I activate or inactivate a configuration?](#how-do-i-activate-or-inactivate-a-configuration)
* [How do I change how many records are processed at a time (batch size)?](#how-do-i-change-how-many-records-are-processed-at-a-time-batch-size)
* [What are Mass Action Logs? How do I know if an error occurs?](#what-are-mass-action-logs-how-do-i-know-if-an-error-occurs)
* [Can I edit the Mass Action Configuration record in Classic or outside the Configure tab in Lightning Experience?](#can-i-edit-the-mass-action-configuration-record-in-classic-or-outside-the-configure-tab-in-lightning-experience)
* [How do I run a single or specific Workflow Rule like I can pick a specific Process Builder or Flow?](#how-do-i-run-a-single-or-specific-workflow-rule-like-i-can-pick-a-specific-process-builder-or-flow)
* [If I schedule an action that updates the records, do my other Process Builders, Workflow Rules, Apex Triggers, etc. fire like normal?](#if-i-schedule-an-action-that-updates-the-records-do-my-other-process-builders-workflow-rules-apex-triggers-etc-fire-like-normal)
* [I don't see SOQL as a Source Type option.](#i-dont-see-soql-as-a-source-type-option)
* [I don't see Apex as a Source Type option.](#i-dont-see-apex-as-a-source-type-option)
* [Error Getting Mass Action Configuration: Timeout trying to establish connection to iframe](#error-getting-mass-action-configuration-timeout-trying-to-establish-connection-to-iframe)
* [Error Getting Mass Action Configuration: Cannot assign read only property 'then' of object](#error-getting-mass-action-configuration-cannot-assign-read-only-property-then-of-object)
* [Error: System.CalloutException: Callout loop not allowed](#error-systemcalloutexception-callout-loop-not-allowed)
* [Error: System.HttpResponse[Status=Bad Request, StatusCode=400] ... An error occurred when trying to start a flow](#error-systemhttpresponsestatusbad-request-statuscode400--an-error-occurred-when-trying-to-start-a-flow)
* [Error: System.HttpResponse[Status=Moved Permanently, StatusCode=301] ... An error occurred when trying to start a flow](#error-systemhttpresponsestatusmoved-permanently-statuscode301--an-error-occurred-when-trying-to-start-a-flow)
* [Error: This app can't be installed (managed package installation)](#error-this-app-cant-be-installed-managed-package-installation)
* [Nothing seems to happen when my Mass Action Configuration runs and the Apex Jobs page lists 0 for Total Batches, Batches Processed, and Failures.](#nothing-seems-to-happen-when-my-mass-action-configuration-runs-and-the-apex-jobs-page-lists-0-for-total-batches-batches-processed-and-failures)
* [My question isn't answered here, how can I contact you about my question or feature request?](#my-question-isnt-answered-here-how-can-i-contact-you-about-my-question-or-feature-request)

---

## What magic enables such awesomeness?!

All this is made possible by the [Salesforce Actions API](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_actions_invocable_custom.htm).


## Why do I see a warning about installing a "Non-Salesforce Application"?

> You’re installing a Non-Salesforce Application that is not authorized for distribution as part of Salesforce’s AppExchange Partner Program.

> Non-Salesforce Applications that are authorized for distribution as part of Salesforce’s AppExchange Partner Program meet certain criteria to participate in Salesforce’s AppExchange Partner Program and undergo an initial security review. Acquisition of Non-Salesforce Applications and any exchange of data between you and the provider of that Non-Salesforce Application are solely between you and the provider.  Salesforce does not warrant or support such applications. For more information, see “Non-Salesforce.com Providers” in the Master Subscription Agreement.

Salesforce displays this warning any time you try to install a managed package that is not registered through the [AppExchange Partner Program](https://trailhead.salesforce.com/content/learn/modules/isvforce_basics?trail_id=isv_developer_beginner). I have not registered with the AppExchange, though completing the [Security Review](https://trailhead.salesforce.com/en/content/learn/modules/sf_partner_community?trail_id=isv_developer_beginner) is on my todo list.

Mass Action Scheduler is a free and open source application. You may [download, review, and deploy the code from GitHub](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler#-install-source-code) if you prefer. I provide a managed package option as an easier way to install the app. If you trust me, then select the option "I acknowledge that I’m installing a Non-Salesforce Application that is not authorized for distribution as part of Salesforce’s AppExchange Partner Program." and click Install/Upgrade.

![screen shot](images/non-salesforce-appexchange-alert.png)


## When would I use a Named Credential?

Starting in [version 2.0](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Release-Notes-v2.0), Named Credentials are optional.

[Named Credentials](https://help.salesforce.com/articleView?id=named_credentials_about.htm&type=5) allow you to specify the context user when actions occur via the Salesforce API.

For example, when you use [Data Loader](https://help.salesforce.com/articleView?id=data_loader.htm&type=5) to export or import records to Salesforce you are prompted to log in.
The user you log in with is the "context user" for those operations which determines what operations are possible as that user and defines the "Last Modified By" for any record updates.
Similarly, the Mass Action Scheduler app will log in to the Salesforce API as a user to run Process Builder, Flow, Quick Actions, etc. operations too.

By default, actions configured with Mass Action Scheduler are performed as the user who last activated them or ran them on demand.
To [specify a different context user](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Specify-the-Running-User-via-Named-Credentials), such as an integration user or automation user, create a Named Credential and update your Mass Action Configuration record to use it.


## What user do the actions run as?

The context user that the Process Builder, Flow, Quick Actions, Email Alerts, Workflow Rules, and Apex run as is determined by the user who last activates the configuration, or who runs it manually, or by the
**Named Credential** chosen when creating the Mass Action Configuration. Generally, you may want this to be an admin user but you can certainly [create and use Named Credentials](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Specify-the-Running-User-via-Named-Credentials) that use non-admin credentials.


## What to do when an admin user becomes inactive?

If the now inactive admin user was the last person to activate a configuration then the scheduled apex job may fail the next time it runs according to this [help article](https://help.salesforce.com/articleView?id=000170879&type=1) and [idea](https://success.salesforce.com/ideaView?id=08730000000KHiX).

To resolve this then as an active admin user deactivate then re-activate the other user's Mass Action Configurations (see next question). This will unschedule and reschedule the background jobs. If the `Schedule Frequency` of the configurations is set to **On Demand** then I do not anticipate any problems because manual mode has no scheduled jobs related to it.

If the now inactive admin user's username and password are associated with a `Named Credential` referenced by a Mass Action Configuration then you will need to either:
1. Update your Mass Action Configuration record to not use a Named Credential, or
2. Update your Mass Action Configuration record to use a different Named Credential, or
3. In Setup, edit the Named Credential associated with the inactive user, ensure the box `Start Authentication Flow on Save` is checked then save so that you are prompted to enter new credentials.


## How do I activate or inactivate a configuration?

On the Mass Action Configuration detail page, click the **Quick Edit** button then check or uncheck the `Active` field then click **Save**.
A Mass Action Configuration that is **inactive** will not run, even if you click the **Run** button to manually kick it off or if you use
automation like Process Builder, Flow, or Apex to call the `MA_RunConfigInvocable` invocable apex class.

![screen shot](images/faq-quick-edit.png)


## How do I change how many records are processed at a time (batch size)?

On the Mass Action Configuration detail page, click the **Quick Edit** button then set the value for `Batch Size` field to be between 1 and 200 then click **Save**.

![screen shot](images/faq-quick-edit.png)


## What are Mass Action Logs? How do I know if an error occurs?

If there is an error when the Mass Action tries to run (e.g. submitting the background apex batch job) then the error will be reported here.
Specific DML errors such as errors due to validation rules, required fields not being assigned, errors in a Flow, or otherwise any errors
that occur within your selected action are **not** reported here because technically the app can't monitor them. Those errors will be reported
however you normally receive such notifications, such as system emails to the administrator.

I recommend that you subscribe to receive [Apex Exception Emails](https://help.salesforce.com/articleView?id=000170712&type=1) as some failures
may prevent the app from ever getting a chance to report the issue via a Mass Action Log record.

You may also [monitor the background batch jobs](https://trailhead.salesforce.com/en/modules/asynchronous_apex/units/async_apex_monitoring) for errors.


## Can I edit the Mass Action Configuration record in Classic or outside the Configure tab in Lightning Experience?

You shouldn't, no. Although technically you _can_ update the Mass Action Configuration record through various means
in Salesforce (it is just data), any method outside of the **Configure** tab or **Quick Edit** button in Lightning Experience are **not supported**
and may cause undesired results or cause your configuration to become inoperable. This is why I provide the **Configure** wizard =)


## How do I run a single or specific Workflow Rule like I can pick a specific Process Builder or Flow?

The Salesforce API does not offer an option to run specific Workflow Rules.
Instead, all Workflow Rules are evaluated and those whose entry criteria are met
are applied to those records. To ensure only a specific Workflow Rule runs then
you will need to adjust the entry criteria.


## If I schedule an action that updates the records, do my other Process Builders, Workflow Rules, Apex Triggers, etc. fire like normal?

Yes. If you schedule an action that causes records to be created, updated, or deleted then the same [rules apply](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_order_of_execution.htm) just as
if you had created, updated, or deleted the records manually with Data Loader or any other means.


## I don't see SOQL as a Source Type option.

Please [add the `SOQL` picklist value](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Release-Notes-v2.0#query-data-the-way-you-want-with-new-soql-source-type) to the "Source Type" field of the "Mass Action Configuration" object.


## I don't see Apex as a Source Type option.

Please [add the `Apex` picklist value](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Release-Notes-v2.1#query-data-the-way-you-want-with-new-apex-source-type) to the "Source Type" field of the "Mass Action Configuration" object.


## Error Getting Mass Action Configuration: Timeout trying to establish connection to iframe

![screen shot](images/faq-timeout-error-iframe.png)

[This error](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues/93) may be due to various reasons, be sure to have done the following:

* [Allow IFraming of Visualforce Pages with Clickjack Protection](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Prerequisites#3-allow-iframing-of-visualforce-pages-with-clickjack-protection)
* Add the same Visualforce domains for clickjack protection to the **Security | CORS** menu in Setup according to [Use CORS to Access Salesforce Resources from Web Browsers](https://help.salesforce.com/articleView?id=extend_code_cors.htm&type=5).
* Ensure the users encountering the issue have been assigned access to the Visualforce pages shipped with Mass Action Scheduler.
    - `LC_APIPage`
    - `LC_VisualforceDomainPage`


## Error Getting Mass Action Configuration: Cannot assign read only property 'then' of object

![screen shot](images/faq-cannot-assign-readonly-property-error.png)

This error can occur if [Freeze JavaScript Prototypes](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/security_freeze_prototypes.htm) is enabled.

1. From Setup, enter `Session` in the Quick Find box, and then select **Session Settings**.
2. Deselect the checkbox for "Freeze JavaScript Prototypes".
3. Click **Save**.

What is happening is that when Freeze JavaScript Prototypes is enabled then
the app is unable to use native [Promises](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/js_promises.htm) and set the `then` action.
I imagine this is a regression in Salesforce as of the Winter '20 release as this was not an issue previously.


## Error: System.CalloutException: Callout loop not allowed

This is a Salesforce Known Issue and limitation. See [Unable to Run Flows That Make Callouts](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues/22).


## Error: System.HttpResponse[Status=Bad Request, StatusCode=400] ... An error occurred when trying to start a flow

Ensure the user represented by the Named Credential used by the Mass Action Configuration has **Force.com Flow User** checked on their user record.

Please check that the `Connected App`, `Auth. Provider`, and `Named Credential` are configured correctly per the [instructions in the wiki](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Prerequisites).

Please check if the admin who last activated the process or flow received an [error email](https://developer.salesforce.com/docs/atlas.en-us.salesforce_vpm_guide.meta/salesforce_vpm_guide/vpm_troubleshoot_email.htm) which may include more details to help troubleshoot.


## Error: System.HttpResponse[Status=Moved Permanently, StatusCode=301] ... An error occurred when trying to start a flow

Usually means there is a problem with the chosen `Named Credential` authenticating to Salesforce. Please check that the `Connected App`, `Auth. Provider`, and `Named Credential` are configured correctly per the [instructions in the wiki](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Prerequisites).


## Error: This app can't be installed (managed package installation)

If you receive the below error message during package installation then please see this [Known Issue](https://success.salesforce.com/issues_view?id=a1p3A000000EjpAQAS):
> Mass_Action_Configuration_Record_Page: Component [force:relatedListSingleContainer] attribute [parentFieldApiName]: The parent record name is invalid.


## Nothing seems to happen when my Mass Action Configuration runs and the Apex Jobs page lists 0 for Total Batches, Batches Processed, and Failures.

Ensure the user represented by the Named Credential used by the Mass Action Configuration has access to the list view or report being used.

![screen shot](images/monitor-jobs-zero-batches.png)


## My question isn't answered here, how can I contact you about my question or feature request?

Please review the [project issue tracker](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues?utf8=%E2%9C%93&q=is%3Aissue) as your question may have already been asked/answered there and just hasn't made it to the FAQ yet.
If you don't find what you're looking for please ask your question or request a feature by opening a new [issue](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/issues). Thank you!