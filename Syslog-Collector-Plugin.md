**Description**

This plugin will listen for incoming Syslog messages from configured devices and deliver them to BOSS.

**Configuration Instructions**

1. Log into your Revolver instance. Go to the "Manage Plugins" page.
2. Click the "Syslog Collector" title, which will expand to show the fields required for configuration.
3. Select a listener port (default is 5140). The lowest port you can select is 2055 (if it's not already in use by another plugin).
4. Click the Configure button.
5. You should see a notification appear telling you the plugin is being configured, and after about ten seconds you should see a second notification appear telling you the plugin has been configured.
6. If the second notification indicates there was an error configuring the plugin, click the Configure button again. It should succeed this time. If it does not, contact the support team.
7. Configure your network devices to send Syslog messages to Revolver on the configured listener port via UDP or TCP.

**Currently Supported Syslog Sources**

* [Cisco ASA firewalls](https://github.com/5thColumn/Revolver/wiki/Cisco-ASA-Firewalls---Syslog-Configuration)
* Cisco Next-Generation IPS (NGIPS)
* Cisco Meraki devices
* Fortinet firewalls
* Fortinet wireless
* Palo Alto firewalls (traffic and threat logs)
* SonicWall firewalls

**Release Notes**

Current Version: 1.5