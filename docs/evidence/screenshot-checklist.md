# Screenshot Evidence Request

This checklist lists the screenshots needed to turn the deployment runbook into a fully evidenced, reproducible installation guide. Send screenshots in the order below. If a screen contains secrets, redact them before sending.

## A. VMware and VM inventory

1A. Windows Server 2019 ISO source/download page or mounted ISO label (do not upload the ISO to GitHub; it is large and may be license-restricted).
1B. Windows Server `winver` or Settings → System → About showing Server 2019 edition/build.

1. VMware Workstation VM list showing Kali, Windows Server, and Ubuntu VMs.
2. Each VM's network adapter settings (NAT / Host-only / VMnet selection).
3. Each VM's hardware summary (CPU, RAM, disk) if available.

## B. Network configuration

4. Kali terminal showing `ip -br addr` and `ip route`.
5. Ubuntu terminal showing `ip -br addr`, `ip route`, and `hostnamectl`.
6. Windows PowerShell showing `ipconfig /all`.
7. Windows PowerShell showing `Test-NetConnection <Ubuntu-current-IP> -Port 9997`.
8. Windows PowerShell showing `Test-NetConnection <Kali-current-IP> -Port 8888`.
9. Ubuntu terminal showing `sudo ss -lntp | grep -E ':9997|:8000|:8089'`.
10. Kali terminal showing `sudo ss -lntp | grep ':8888'`.

## C. Ubuntu and Splunk Enterprise

11. Ubuntu Settings / About showing Ubuntu 24.04.3 LTS (or terminal `lsb_release -a`).
12. Terminal showing `lsblk -f`, `sudo parted /dev/sda print free`, and `df -h /` **after disk expansion**.
13. Terminal showing `dpkg -s splunk | grep -E 'Status|Version|Architecture'`.
14. Terminal showing `sudo /opt/splunk/bin/splunk version`.
15. Terminal showing `sudo /opt/splunk/bin/splunk status`.
16. Splunk Web login or home page (never show credentials).
17. Splunk Settings → Forwarding and receiving → Receiving Port showing TCP 9997.
18. Terminal showing listener on 9997.
19. Splunk health/messages page after disk recovery, showing no current indexing-paused warning.

## D. Windows Server and Universal Forwarder

20. Windows Server edition/build (Settings → System → About or `winver`).
21. Apps / Programs showing Splunk Universal Forwarder version.
22. Windows Services showing SplunkForwarder Running.
23. Explorer showing the Universal Forwarder installation folder.
24. `inputs.conf` contents (if present; redact sensitive values).
25. `outputs.conf` contents (redact sensitive values).
26. PowerShell output of `splunk.exe btool inputs list --debug`.
27. PowerShell output of `splunk.exe btool outputs list --debug`.
28. PowerShell output of `splunk.exe list forward-server` showing the active destination.
29. Event Viewer → Windows Logs → Security showing relevant events.
30. Event Viewer → Microsoft-Windows-PowerShell → Operational if this channel is used.
31. Local Security Policy / audit policy settings for Process Creation and any optional Object Access / Filtering Platform Connection settings actually enabled.

## E. Kali and Caldera

32A. Kali `ip -br addr` and `tailscale ip -4` (if authenticated).
32B. Caldera repository/version and dependency installation evidence.
32C. Terminal showing Python virtual environment activation and dependency installation result.
32D. Caldera server startup output and listener on TCP 8888.
32E. Windows-to-Kali TCP 8888 test using the current Tailscale IP/hostname.

32. Kali OS/version and terminal showing the Caldera installation directory.
33. Terminal history or installation notes showing the actual Caldera installation steps (do not include tokens/passwords).
34. Caldera version and server startup status.
35. Caldera web dashboard.
36. Caldera Agents page showing the Windows agent online.
37. Caldera operation details for the infostealer scenario.
38. Per-ability results/status and timestamps.
39. Windows-side evidence corresponding to the executed abilities.

## F. Tailscale on all three VMs

40A. Tailscale client installed and signed in on Kali Linux.
40B. Tailscale client installed and signed in on Windows Server.
40C. Tailscale client installed and signed in on Ubuntu.
40D. Tailscale admin/device list showing all three devices in the same tailnet (hide account details if desired).
40E. Peer ping/connectivity tests between each required pair using Tailscale IPs or MagicDNS names.

## F. Tailscale — only when deferred validation resumes

40. `tailscale status` on Kali.
41. `tailscale status` on Windows Server.
42. `tailscale status` on Ubuntu.
43. One successful peer connectivity test in each required direction.

## G. Infostealer hunting and Splunk

44. Splunk search showing host/source/sourcetype inventory.
45. Search results for Security Event 4688, if available.
46. Search results for browser credential-store path references (do not expose credential contents).
47. Search results for Security Event 4663 only if Object Access auditing and SACL are configured.
48. Search results for Security Event 5156 only if Filtering Platform auditing is configured.
49. PowerShell Event 4104 results only if Script Block Logging is enabled.
50. One expanded representative event with relevant fields visible.
51. Correlated timeline / IOC pivot results.
52. Benign test result and positive infostealer lab test result.

## Sending guidance

- Send 3–5 screenshots per batch so they can be reviewed carefully.
- Include the section/item numbers in your message (for example: “B4–B6”).
- If a requested screen does not exist or a command fails, send the exact error instead of trying to hide or fix it first.
- Do not send passwords, authentication keys, tokens, browser credential databases, or recovered credentials.
- Screenshots are evidence, not proof by themselves: where appropriate, pair a UI screenshot with command output or an actual Splunk search result.


## H. Windows Server preparation and integration evidence

53. VMware Workstation library showing the three lab VMs (Kali, Windows Server 2019, Ubuntu).
54. Windows Server desktop plus winver/Settings About showing edition and build. The submitted desktop currently shows Server 2019 Datacenter Evaluation, build 17763.
55. VMware hardware settings for each VM showing CPU, RAM, disk, and NAT adapter. Capture current settings; do not rely on old screenshots after changes.
56. Windows elevated PowerShell showing Get-Service VMTools after VMware Tools installation.
57. Ubuntu terminal showing open-vm-tools package/service validation.
58. Kali terminal showing open-vm-tools package/service validation.
59. A harmless clipboard copy/paste test between host and each guest (no secrets).
60. Windows PowerShell showing Chrome installation/version validation.
61. Windows PowerShell showing Get-NetFirewallProfile and Get-MpComputerStatus, demonstrating protections remain enabled.
62. Ubuntu terminal showing tailscale status and tailscale ip -4 (redact account identifiers if desired).
63. Windows PowerShell showing tailscale status and tailscale ip -4.
64. Kali terminal showing tailscale status and tailscale ip -4.
65. Windows-to-Ubuntu Test-NetConnection to the Ubuntu Tailscale IP on TCP 9997.
66. Ubuntu terminal showing Splunk receiver listening on TCP 9997.
67. Redacted effective outputs.conf / btool outputs list --debug showing the Ubuntu Tailscale IP and port 9997.
68. Splunk list forward-server showing the receiver active.
69. Splunk search showing fresh Windows events arriving from the target host.
70. Windows-to-Kali Test-NetConnection to the Kali Tailscale IP on the verified Caldera agent port.
71. Caldera agent deployment instructions/command generated by the running Caldera instance (redact tokens and sensitive URLs).
72. Caldera Agents page showing the Windows agent online.
73. Caldera infostealer operation details with per-ability outcomes and timestamps.
74. Any temporary, narrowly scoped firewall rule and its removal after the test. Do not capture or publish secrets.

Never submit screenshots containing passwords, Tailscale auth keys, Caldera one-time tokens, browser credential database contents, recovered credentials, or unredacted personal data.
