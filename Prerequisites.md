[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Getting Started](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Getting-Started) >
Prerequisites

---

🚨 Before installing the app, please follow these setup instructions first.

1. [Enable Lightning Experience](#1-enable-lightning-experience)
2. [Enable My Domain](#2-enable-my-domain)
3. [Allow IFraming of Visualforce Pages with Clickjack Protection](#3-allow-iframing-of-visualforce-pages-with-clickjack-protection)

Note that [Trailhead Playgrounds](https://trailhead.salesforce.com/en/modules/trailhead_playground_management) and [Scratch orgs](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs.htm) already have Lightning Experience and My Domain enabled. If using those environments to test the app then you can skip to step 3.

---

## 1. Enable Lightning Experience

The configuration wizard of Mass Action Scheduler is designed to be used in Lightning Experience. You do not have to roll out Lightning Experience to your users if you are still on Classic, but as the admin when configuring the tool you do need to switch over to Lightning Experience.

* [Read the documentation](https://help.salesforce.com/articleView?id=lex_do_it_intro.htm&type=5)
* [Learn how with Trailhead](https://trailhead.salesforce.com/en/modules/lex_migration_introduction/units/lex_migration_introduction_administration)
* [Plan your journey to Lightning Experience](http://lightningtransitionlearningmap.com/)

[![Journey to Lightning Experience](images/journey-to-lightning-experience.png)](http://lightningtransitionlearningmap.com/)

## 2. Enable My Domain

You must enable My Domain in your org and deploy it to your users to use Lightning components in Lightning tabs, Lightning pages, as standalone apps, as actions and action overrides, as custom Lightning page templates, or elsewhere in your org.

When My Domain isn’t deployed in your org, user interface controls related to Lightning components may be hidden or inactive. Lightning components added to pages, tabs, and so on, don’t run and may be omitted, or display a placeholder error message.

* [Read the documentation](https://help.salesforce.com/articleView?id=domain_name_overview.htm&type=5)
* [Learn how with Trailhead](https://trailhead.salesforce.com/en/modules/identity_login/units/identity_login_my_domain)

[![Enable My Domain](images/setup-enable-my-domain.png)](https://trailhead.salesforce.com/en/content/learn/modules/identity_login/identity_login_my_domain)
> In this example the subdomain name chosen is `jedeye-tech` (1). Salesforce supplies the rest of the domain name (2). In this example we're using a Developer Edition org, so the domain name is `-dev-ed.my.salesforce.com`. Your production org will have the `my.salesforce.com` suffix.

## 3. Allow IFraming of Visualforce Pages with Clickjack Protection

If you've enabled clickjack protection for Visualforce pages in [Session Settings](https://help.salesforce.com/articleView?id=admin_sessions.htm&type=5), then Salesforce blocks those pages from being iframed and the Mass Action Configuration wizard won't work correctly.

This is pertinent because the Mass Action Configuration wizard Lightning component communicates with the REST API by iframing Visualforce pages.

To allow iframes of Visualforce pages with clickjack protection enabled:

1. From Setup, enter `session` in the Quick Find box, then click **Session Settings**.
2. In the Whitelisted Domains for Visualforce Inline Frames section, click **Add Domain**.
    - Enter `https://*.lightning.force.com`, then click **Save and New**.
    - Enter `https://*.visualforce.com`, then click **Save and New**.
    - Enter `https://*.visual.force.com`, then click **Save**.
3. Click **Save**.

![screen shot](images/session-settings-whitelist-iframe-domains.png)

While you're in Session Settings, you might consider enabling clickjack protection if you haven't already. If you have external sites, integrations, or communities that iframe your Visualforce pages, you'll want to test that they still work. You may find that you need to add more domains to the whitelist.

1. In the Clickjack Protection section of Session Settings page in Setup, select both:
    - **Enable clickjack protection for customer Visualforce pages with standard headers**
    - **Enable clickjack protection for customer Visualforce pages with headers disabled**
2. Click **Save**.

Learn more about clickjacking in the [Prevent Clickjacking unit](https://trailhead.salesforce.com/en/content/learn/modules/secdev_application_logic_vulnerabilities/secdev_app_logic_clickjacking) of the [App Logic Vulnerability Prevention](https://trailhead.salesforce.com/content/learn/modules/secdev_application_logic_vulnerabilities) module on Trailhead.

Learn more about using Visualforce in Lightning Experience in the [Explore the Visualforce App Container](https://trailhead.salesforce.com/en/content/learn/modules/lex_dev_visualforce/lex_dev_visualforce_container) unit of the [Visualforce & Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_dev_visualforce) module on Trailhead.