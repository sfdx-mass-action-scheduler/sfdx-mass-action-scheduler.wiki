[Home](../wiki)

---

Before installing the app, please follow these setup instructions first.

Table of Contents
-----------------

1. [Enable Lightning Experience](#1-enable-lightning-experience)
2. [Enable My Domain](#2-enable-my-domain)
3. [Disable Clickjack Protection for Visualforce Pages](#3-disable-clickjack-protection-for-visualforce-pages)

Note that [Trailhead Playgrounds](https://trailhead.salesforce.com/en/modules/trailhead_playground_management) and [SFDX scratch orgs](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs.htm) already have Lightning Experience and My Domain enabled. If using those environments to test the app then you can skip to step 3.

---

# 1. Enable Lightning Experience

You do not have to roll it out to your users but as the admin when configuring the tool you do need to be in Lightning Experience.

* [Documentation](https://help.salesforce.com/articleView?id=lex_do_it_intro.htm&type=5)
* [Trailhead](https://trailhead.salesforce.com/en/modules/lex_migration_introduction/units/lex_migration_introduction_administration)


# 2. Enable My Domain

You must enable My Domain to your org as a requirement of using custom Lightning components.

* [Documentation](https://help.salesforce.com/articleView?id=domain_name_overview.htm&type=5)
* [Trailhead](https://trailhead.salesforce.com/en/modules/identity_login/units/identity_login_my_domain)


# 3. Disable Clickjack Protection for Visualforce Pages

You must disable [clickjack protection](https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/admin_sessions.htm) because the Mass Action Configuration wizard Lightning component communicates with the REST API by iframing Visualforce pages. If clickjack protection for Visualforce pages is enabled, then Salesforce blocks those pages from being iframed and the Mass Action Configuration wizard won't work correctly.

![screen shot](https://github.com/douglascayers-org/sfdx-mass-action-scheduler/blob/master/images/session-settings-disable-clickjack-protection.png)

This setting does not affect already configured and scheduled configurations, they will run fine with or without clickjack protection enabled. This setting only affects the configuration wizard for an admin to create or edit configurations.

If you have concerns about disabling this setting, know that you can temporarily disable clickjack protection for Visualforce pages while you use the Mass Action Configuration wizard and then re-enable clickjack protection once you're done.

To disable clickjack protection for Visualforce pages:

1. From Setup, enter `session` in the Quick Find box, then click **Session Settings**.
2. In the Clickjack Protection section, deselect both:
    - **Enable clickjack protection for customer Visualforce pages with standard headers**, and
    - **Enable clickjack protection for customer Visualforce pages with headers disabled**
3. Click **Save**.