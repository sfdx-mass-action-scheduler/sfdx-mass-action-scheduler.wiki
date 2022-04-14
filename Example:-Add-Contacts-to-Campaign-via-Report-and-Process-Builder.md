[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Getting Started](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Getting-Started) >
[Examples](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Examples) >
Add Contacts to Campaign via Report and Process Builder

---

First, create a list view or report that identifies the source records you want to process.
In this example I have created a report using a Cross Filter to identify contacts that are not already members of a campaign I want to add them to.

![screen shot](images/example-contact-to-campaign-report.png)

Second, create the action you want to apply to the source records.
In this example I have created a process builder on Contact object that creates a CampaignMember record.

![screen shot](images/example-contact-to-campaign-process-builder.png)

![screen shot](images/example-contact-to-campaign-process-builder2.png)

![screen shot](images/example-contact-to-campaign-process-builder3.png)

Third, create a Mass Action Configuration record that ties the source and target action together with (optionally) schedule for how often to run this configuration.

![screen shot](images/example-contact-to-campaign-source.png)

![screen shot](images/example-contact-to-campaign-action.png)

![screen shot](images/example-contact-to-campaign-mapping.png)

![screen shot](images/example-contact-to-campaign-schedule.png)