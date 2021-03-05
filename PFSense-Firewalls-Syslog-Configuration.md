**Log into your PFSense firewall web interface as an administrator, then:**
1. From the top menu bar, click the Status dropdown and then click the System Logs item.
2. Click Settings.
3. Set the Log Message Format dropdown to "syslog".
4. We recommend checking the boxes to enable logging of packets matched from both the default block rules and the default pass rules.
5. Optionally, click the checkbox to the right of the Local Logging label to disable writing files to the local disk. This will greatly reduce local storage requirements on your firewall.
5. In the Remote Logging Options section, check the box to the right of the Enable Remote Logging label.
6. Set the Source Address dropdown to the interface that is facing your Revolver appliance (most likely WAN). If unsure, set to Default (any).
7. Set the IP Protocol dropdown to IPv4.
8. In the first blank text field to the right of the "Remote log servers" label, set the text as revolver_ip_address:revolver_syslog_port. For example, if your Revolver appliance IP address is 192.168.1.5 and the syslog plugin is running on the default port of 5140, you would set this text field to: 192.168.1.5:5140
9. In the Remote Syslog Contents section, make sure the following checkmarks are checked:
  * System Events
  * Firewall Events
  * DNS Events
  * PPP Events
  * General Authentication Events
  * Captive Portal Events
  * VPN Events
  * Gateway Monitor Events
  * Routing Daemon Events
  * Wireless Events
10. Click the Save button at the bottom of the page.
11. Finally, if there are any other specific firewall rules you want to enable logging for, navigate to the firewall rules section by clicking the Firewall dropdown on the top menu bar, then clicking Rules.
  * For each rule you want to enable logging on when hit, click the Edit button (pencil icon) to the far right of the rule.
  * In the Extra Options section, make sure the checkbox to the right of the Log label is checked, then click the Save button at the bottom of the page.
  * Note that in the future if you add new firewall rules that you want logging on, make sure to check the Log checkbox in the rule edit page.