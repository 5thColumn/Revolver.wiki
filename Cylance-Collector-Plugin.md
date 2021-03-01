**Description**

This plugin will gather all events from your endpoints that are protected by Cylance and deliver them to BOSS.

**Configuration Instructions**

1. Log in to the Cylance web console **as an administrator**.
2. Select Settings, then Integrations.
3. Click "Add Application".
4. Enter an application name. **This must be a unique name.**
5. Select the access privileges for the console data type
        # TODO: list required privileges
6. Click Save. The credentials you will need will be displayed.
7. Copy and paste the Application ID, Application Secret, and Tenant ID into a text editor.
8. Log into your Revolver instance and navigate to Manage Plugins.
9. Select the arrow next to Cylance Collector to expand the section and enter the keys (from Step 7) into their respective fields.
10. Click Configure.
11. You will receive a notification that the plugin is in the process of being configured. After a few moments, you will receive a second notification that the plugin has been configured and is ready for use. Note: If the second notification indicates there was an error configuring the plugin, select Configure again. It should succeed this time. If it does not, contact the 5thColumn support team.

**Release Notes**

Current Version: 1.0
* Initial release