**Description**

This plugin will listen for incoming Netflow data from configured network devices and deliver them to BOSS.

**Configuration Instructions**

1. Log into your Revolver instance. Go to the "Manage Plugins" page.
2. Click the "Netflow Collector" title, which will expand to show the fields required for configuration.
3. Select a listener port (default is 2055). The lowest port you can select is 2055.
4. Click the Configure button.
5. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
6. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.
7. Configure your network devices to send Netflow data to Revolver on the configured listener port via UDP.

**Supported Netflow Versions**
* v1
* v5
* v6
* v7
* v8
* v9
* ipfix

**How to Configure Netflow Export on Network Devices**
* [Cisco ASA firewalls](https://github.com/5thColumn/Revolver/wiki/Cisco-ASA-Firewalls---Netflow-Configuration)

**Release Notes**

Current Version: 1.5