**Description**

This plugin will gather statistics from your Cisco ESA appliance on an hourly basis and deliver them to BOSS.

**Configuration Instructions**

1. Log into the web management interface of your Cisco ESA appliance.
2. Hover over the Network dropdown, and click "IP Interfaces".
3. Click the link marked Management.
4. Look for the "AsyncOS API" section. Make sure the "AsyncOS API HTTPS" checkbox is checked. Note down the port listed to the right side of the same line (the default is 6443).
5. Log into your Revolver instance. Go to the "Manage Plugins" page.
6. Click the "Cisco ESA Collector" title, which will expand to show the fields required for configuration.
7. In the "ESA Appliance Management Address" field, insert the IP or hostname of the management interface of your ESA appliance.
8. Insert the port you noted, or leave the default of 6443.
9. Insert the username and password **for a local account (i.e. not AD-connected) on your ESA appliance. This plugin will not work unless it has the credentials for a local account with API access permitted.**
10. Click the Configure button.
11. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
12. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.

**Release Notes**

Current Version: 1.2