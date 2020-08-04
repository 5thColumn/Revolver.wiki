**Description**

This plugin will gather log messages from your Cisco ESA appliance every 5 minutes and deliver them to BOSS.

**Configuration Instructions**

1. Log into the web management interface of your Cisco ESA appliance(s).
2. Hover over the Network dropdown, and click "IP Interfaces".
3. Click the link marked Management.
4. Make sure the FTP option in the Services section is checked. If it is not, select it and then submit and commit the change.
5. Log into your Revolver instance. Go to the "Manage Plugins" page.
6. Click the "Cisco ESA Collector" title, which will expand to show the fields required for configuration.
7. In the "ESA Appliance Management Addresses" field, insert the IP or hostname of the management interface of your ESA appliance(s) -- comma-separated if you have multiple appliances.
8. Insert the username and password of an account with administrative privileges on your ESA appliance.
9. Set the Syslog port to match the port of your enabled Syslog plugin.
10. Click the Configure button.
11. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
12. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.

**General Notes**
* Logs gathered via this plugin will be stored in the syslog index in BOSS

**Release Notes**

Current Version: 1.5