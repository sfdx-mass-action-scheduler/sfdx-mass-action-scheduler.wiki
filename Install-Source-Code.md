[Home](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Home) >
[Getting Started](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Getting-Started) >
Install Source Code

---

### 🚨 Prerequisites

Before installing the app, please follow [these setup instructions](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Prerequisites) first.

### 🔧 Install Source Code

> ⚠️ For general use of Mass Action Scheduler you don't need to deploy the source code. I recommend that you [install the managed package](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/wiki/Install-Package) instead as it's easy, simple, and you don't have to worry about Apex test coverage on deployment.

For developers wanting to 🔍 explore or 💻 make changes to the code, keep reading.

This repository is organized using [Salesforce DX](https://trailhead.salesforce.com/en/trails/sfdx_get_started).
You may install the source code from GitHub and make any desired adjustments.
You are responsible for ensuring unit tests meet your org's validation rules and other requirements. Please review this project's [license](https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler/blob/master/LICENSE) regarding source code changes and derivative works.

1. First, clone the repository (or your fork).

    ```
    git clone https://github.com/sfdx-mass-action-scheduler/sfdx-mass-action-scheduler.git
    ```

2. Change directory into the project folder.

    ```
    cd sfdx-mass-action-scheduler
    ```

3. Create a new scratch org.

    ```
    sfdx force:org:create -a mas -s -f config/project-scratch-def.json
    ```

4. Push the source metadata into your scratch org.

    ```
    sfdx force:source:push
    ```

5. Assign the permission set to your user.

    ```
    sfdx force:user:permset:assign -n Mass_Action_Admin
    ```

6. Create a test account, only required for the report tests.

    ```
    sfdx force:data:record:create --sobjecttype Account --values "Name='dca_mass_action: MA Test Account'"
    ```

7. Run unit tests.

    ```
    sfdx force:apex:test:run --codecoverage --resultformat human --wait 10
    ```

8. Open the scratch org and enjoy!

    ```
    sfdx force:org:open --path //lightning/o/Mass_Action_Configuration__c/list
    ```