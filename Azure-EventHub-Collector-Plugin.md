**Description**

This plugin listens for events written from an Azure EventHub instance and delivers them to BOSS.

**Configuration Instructions**

_Revolver_
1. Log into your Revolver instance. Go to the "Manage Plugins" page.
2. Click the "Azure EventHub Collector" title, which will expand to show the fields required for configuration.
3. Configure the desired port (or leave as default), then click the Configure button.
4. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.

_Azure_
1. Open an Incognito Window in Chrome (to avoid any caching issues) and log into your Azure account.
2. Configure a Storage Account with the following details:
   * New resource group name: sg-azpluginrevolver
   * Storage account name: azpluginrevolver
   * Location: (US) South Central US
   * Performance: Standard
   * Account kind: Storage (general purpose v1)
   * Replication: Locally-redundant storage (LRS)
   * Access tier (default): Hot
3. Configure an EventHub Namespace with the following details:
   * Name: client-revolver
   * Pricing tier: Standard (20 Consumer groups, 1000 Brokered connections)
   * Enable Kafka
   * Uncheck the option "Make this namespace zone redundant"
   * Resource group: sg-azpluginrevolver
   * Location: (US) South Central US
   * Uncheck the option "Enable Auto-Inflate"
4. Configure an EventHub with the following details:
   * Name: evh-basic-revolver
   * Partition count: 2
   * Message retention: 1 day
   * Capture: off
5. Configure the App Function with the following details:
   * Resource group: sg-azpluginrevolver
   * Name: azfun-client-azplugin-revolver-evh
   * Publish: code
   * Runtime stack: Node.js
   * Version: 12
   * Location: (US) South Central US
   * Click on functions +, then In-portal, then More templates, then Finish and view templates.
   * Click on Azure EventHub trigger
      * Name: EventHubTrigger
      * EventHub consumer group: $Default
      * Eventhub connection: namespace: client-revolver- / event hub: evh-basic-revolver / policy: RootManageSharedAccessKey (namespace policy)
      * EventHub name: evh-basic-revolver
      * Replace index.js with the code in the section below.
6. Click save.
7. Click on console, and run the following (you may see warnings but they are okay to ignore): ```npm install axios```
8. Click on azfun-revolver-evh in the left panel.
9. Click on configuration.
10. Click on new application setting and configure with the settings below (replace a.b.c.d with the Revolver appliance IP address):
    * Name: connection_logging_endpoint
    * value: http://a.b.c.d:31500/api/v1/log
11. Click save.
12. Click on EventHub Trigger name (EventHubTrigger) and then run the function.

_index.js_
```
// This product includes software developed at 5THCOLUMN (https://www.5thcolumn.net/).
// Copyright 2019 5THCOLUMN LLC

const axios = require('axios')

const VERSION = '2.0.0';

const FC_LOGGING_ENDPOINT = process.env["connection_logging_endpoint"];

const options = {
  headers: {'Content-Type': 'application/json'}
};

module.exports = async function (context, eventHubMessages) {

    //Ensure proper Application Settings exist in Azure Function App
    if (!FC_LOGGING_ENDPOINT) {
        context.log.error(
            'You must configure your logging endpoint before starting this function'
        );
        return;
    }

    context.log(`JavaScript eventhub trigger function called for message array ${eventHubMessages}`);

    //Process the messages
    eventHubMessages.forEach((message, index) => {
        context.log(`Processed message ${message}`);

        axios.post(FC_LOGGING_ENDPOINT, message, options)
        .then((res) => {
            context.log(`HTTP statusCode from ${FC_LOGGING_ENDPOINT}: ${res.statusCode}`)
            console.log(res)
        })
        .catch((error) => {
            console.error(error)
        })
    });
};
```

**Currently Supported Sources**
* Azure Active Directory logs

**Release Notes**

Current Version: 1.3