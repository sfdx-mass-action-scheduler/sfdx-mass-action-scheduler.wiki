[Home](../wiki)

---

Before installing the app, please follow these setup instructions first.

Table of Contents
-----------------

1. [Enable Lightning Experience](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Pre-Requisites-Instructions#1-enable-lightning-experience)
2. [Enable My Domain](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Pre-Requisites-Instructions#2-enable-my-domain)
3. [Create Named Credential](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Pre-Requisites-Instructions#3-create-named-credential)

Note that [Trailhead Playgrounds](https://trailhead.salesforce.com/en/modules/trailhead_playground_management) and [SFDX scratch orgs](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs.htm) already have Lightning Experience and My Domain enabled. If using those environments to test the app then you can skip to step 3.

Note that step 3 can be done automatically for you by navigating in app to the [Mass Action Auth. Setup](https://www.youtube.com/watch?v=CCTF7YMbbWo&list=PL-oxrNbxQl3_7y3--ZUs1IlkTQc9oKpDh&t=0s&index=3) page.

---

# 1. Enable Lightning Experience

You do not have to roll it out to your users but as the admin when configuring the tool you do need to be in Lightning Experience.

* [Documentation](https://help.salesforce.com/articleView?id=lex_do_it_intro.htm&type=5)
* [Trailhead](https://trailhead.salesforce.com/en/modules/lex_migration_introduction/units/lex_migration_introduction_administration)


# 2. Enable My Domain

You must enable My Domain to your org as a requirement of using custom Lightning components.

* [Documentation](https://help.salesforce.com/articleView?id=domain_name_overview.htm&type=5)
* [Trailhead](https://trailhead.salesforce.com/en/modules/identity_login/units/identity_login_my_domain)


# 3. Create Named Credential

Starting in [version 2.0](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Upgrading-to-Release-2.0), Named Credentials are optional.

* [Specify the Running User via Named Credentials](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/wiki/Specify-the-Running-User-via-Named-Credentials)