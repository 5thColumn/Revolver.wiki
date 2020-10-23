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
5.

**Currently Supported Sources**
* Azure Active Directory logs

**Release Notes**

Current Version: 1.3