**Description**

This plugin will gather log messages from your Cisco Cloud ESA appliance every 5 minutes and deliver them to BOSS.

**Configuration Instructions**

1. Log in to your Revolver instance and navigate to the **Manage Plugins** page.
2. Select the arrow next to **Cisco Cloud ESA Collector** to expand the section and see the fields required to complete the configuration process.
3. Enter the Cloud ESA Appliance Management Address, the Cloud ESA Appliance Username, the Cloud ESA Appliance Password, and the Syslog port and select Configure.
    * For the **Username** and **Password**, enter the information associated with an account with administrative privileges on your Cloud ESA appliance. 
    * For the **Syslog port**, enter the port that matches the port of your enabled Syslog plugin.
4. You will receive a notification that the plugin is in the process of being configured. After a few moments, you will receive a second notification that the plugin has been configured and is ready for use. 

**Note:** If the second notification indicates there was an error configuring the plugin, click Configure again. It should succeed this time. If the error persists, contact the support team.

___
**Release Notes**

Current Version: v1.0