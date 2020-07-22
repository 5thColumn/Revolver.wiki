**Description**

This plugin will gather all events in real-time from your endpoints that are protected by Cisco AMP and deliver them to BOSS. Note that to be protected the endpoint must have the Cisco AMP agent installed on it.

**Configuration Instructions**

1. Navigate to [https://amp.cisco.com](https://amp.cisco.com) and log into your account.
2. Click the Accounts dropdown, and click "API Credentials".
3. Click the "New API Credential" button.
4. Insert BOSS for application name, and **select "Read & Write" for scope. The plugin will not work unless you select "Read & Write".**
5. Click the Create button.
6. Note down the 3rd Party API Client ID and API Key and **store them in a secure place. If you lose the credentials you will have to generate new ones.**
7. Log into your Revolver instance. Go to the "Manage Plugins" page.
8. Click the "Cisco AMP Collector" title, which will expand to show the fields required for configuration.
9. Insert the tokens you received in step #6 into the correct fields, then click the Configure button.
10. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
11. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.

**Release Notes**

Current Version: 1.4