**Description**

This plugin will gather all logs from your Cisco Umbrella account, which will contain all DNS queries received from your endpoints and actions taken, and deliver them to BOSS. The log gathering occurs in a batch process every ten minutes.

**Configuration Instructions**

1. Navigate to [https://login.umbrella.com](https://login.umbrella.com) and log into your account.
2. Click the Policies dropdown, then click "All Policies" under Management.
3. If you have a policy already that is applied to all identities, edit it. Otherwise, create a new policy with the Add button at the top right corner, and make sure it is applied to all identities.
4. Click the "ADVANCED SETTINGS" dropdown. Make sure "Log All Requests" is selected, then click the SAVE button.
5. Click the Admin dropdown, then click "Log Management".
6. _DETAILS PENDING (need new account to create)_. Create a Cisco-managed S3 storage account to log all requests to.
7. Note down the AWS S3 Access Key ID, the AWS S3 Secret Access Key, and the AWS S3 Data Path and **store them in a secure place. If you lose the credentials you will have to generate new ones.**
8. Log into your Revolver instance. Go to the "Manage Plugins" page.
9. Click the "Cisco Umbrella Collector" title, which will expand to show the fields required for configuration.
10. Insert the values you received in step #7 into the correct fields, then click the Configure button.
11. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
12. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.

**Release Notes**

Current Version: 1.6