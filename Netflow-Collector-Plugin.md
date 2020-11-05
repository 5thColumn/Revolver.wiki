The Netflow Collector plugin listens for incoming Netflow data from configured network devices and delivers them to BOSS. Recommended versions include:
* v1
* v5
* v6
* v7
* v8
* v9
* ipfix

To configure:

1. Log in to your Revolver instance and navigate to **Manage Plugins**.
2. Select the arrow next to **Netflow Collector** to expand the section and see the fields required for configuration.
3. Select a listener port (default is 2055).
**Note:** The lowest port you can select is 2055.
4. Select **Configure**.
5. You will receive a notification that the plugin is in the process of being configured. After a few moments, you will receive a second notification that the plugin has been configured and is ready for use.
**Note:** If you receive an error notice after configuring the plugin, select **Configure** again. If the error persists, contact the support team.
6. On your network devices, configure them to send Netflow data to Revolver on the configured listener port via UDP.

**Release Notes**

Current Version: 1.5