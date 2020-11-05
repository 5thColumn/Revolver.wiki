The Syslog Collector plugin listens for incoming Syslog messages from configured devices and delivers them to BOSS. Supported Syslog Sources include:
* Cisco ASA firewalls
* Cisco Next-Generation IPS (NGIPS)
* Cisco Meraki devices
* Fortinet firewalls
* Fortinet wireless
* Palo Alto firewalls (traffic and threat logs)
* SonicWall firewalls

To configure:

1. Log in to your Revolver instance and navigate to **Manage Plugins**.
2. Select the arrow next to **Syslog Collector** to expand the section and see the fields required for configuration.
3. Select a listener port (default is 5140).
**Note:** The lowest port you can select is 2055 (if it's not already in use by another plugin).
4. Select Configure.
5. You will receive a notification that the plugin is in the process of being configured. After a few moments, you will receive a second notification that the plugin has been configured and is ready for use.
**Note:** If you receive an error notice after configuring the plugin, select **Configure** again. If the error persists, contact the support team.
6. On your network devices, configure them to send Syslog messages to Revolver on the configured listener port via UDP or TCP.

**Release Notes**

Current Version: 1.5