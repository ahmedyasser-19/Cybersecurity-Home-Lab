# SOC Lab Evidence Index

Capture sanitized evidence for each platform milestone. Redact passwords, tokens, private keys, browser secrets, and personal data before committing screenshots. Each evidence reference belongs immediately after the relevant procedure or finding; this index is the central cross-reference.

## A. VMware and VM inventory

1. VMware Workstation VM library showing Kali, Windows Server 2019, and Ubuntu.
2. Each VM's network adapter settings.
3. Each VM's hardware summary (CPU, RAM, disk).
4. Windows Server `winver` or Settings → System → About.
5. Windows Server VMware Tools installation evidence: mounted VMware Tools media / installer and completed setup.
6. Windows Server elevated PowerShell showing `Get-Service VMTools` with the service Running.
7. A harmless clipboard copy/paste test between host and Windows Server.

## B. Network and Tailscale

8. Kali terminal showing `ip -br addr` and `ip route`.
9. Ubuntu terminal showing `ip -br addr`, `ip route`, and `hostnamectl`.
10. Windows PowerShell showing `ipconfig /all`.
11. Tailscale admin device list showing the three lab VMs (redact account details).
12. Tailscale status and IPv4 address on each VM.
13. Required peer connectivity tests. Tailscale validation remains deferred until this phase resumes.
14. Windows-to-Ubuntu TCP 9997 test using the currently approved receiver address.
15. Ubuntu listener showing TCP 9997.
16. Windows-to-Kali Caldera service connectivity test using the verified current port.

## C. Ubuntu and Splunk Enterprise

17. Ubuntu release/version.
18. Disk layout and current free space.
19. Splunk package version and status.
20. Splunk service status.
21. Splunk Web home/search interface (no credentials visible).
22. Splunk receiving configuration showing TCP 9997.
23. Ubuntu listener showing TCP 9997.
24. Splunk health/messages page showing indexing is not paused.
25. Splunk Data Summary showing expected Windows host, sources, and sourcetypes.

## D. Windows Server and Universal Forwarder

26. Windows Server edition/build.
27. Splunk Universal Forwarder version and service status.
28. Effective inputs and outputs using `splunk.exe btool inputs list --debug` and `btool outputs list --debug`.
29. Forwarder active receiver using `splunk.exe list forward-server`.
30. Event Viewer showing Sysmon Operational channel and recent events.
31. Windows Services showing the Sysmon service Running.
32. Redacted Sysmon configuration file and configuration hash/version if available.
33. Windows Security, System, and Application channels where relevant.
34. Windows elevated PowerShell showing `Get-Service VMTools` (VMware Tools Running).
35. Windows elevated PowerShell showing `Get-NetFirewallProfile` and `Get-MpComputerStatus`; protections should remain enabled.

## E. Kali and MITRE Caldera

36. Kali OS/version and Caldera installation/version evidence.
37. Caldera server startup and listener evidence.
38. Caldera dashboard.
39. Caldera Agents page showing the Windows agent online.
40. Case-specific operation details and per-ability outcomes, with timestamps and secrets redacted.
41. Corresponding Windows endpoint telemetry and Splunk search results.

## F. Splunk telemetry, hunting, and IOC analysis

42. Search showing host/source/sourcetype inventory.
43. Sysmon EventCode inventory for the Windows host.
44. Expanded representative Sysmon event showing relevant process/network/file fields.
45. Hunting results for the selected case-study hypothesis.
46. IOC pivot results with source context.
47. Investigation timeline showing event references and correlation rationale.
48. Positive and benign test results for any proposed detection.

### Threat-hunting screenshot placeholders

| Stage | Required filename |
|---|---|
| Workflow overview | `TH-00-workflow-overview.png` |
| Expanded event fields | `TH-01-expanded-sysmon-event.png` |
| 00 — Telemetry inventory | `TH-02-telemetry-inventory.png` |
| 01 — Process baseline | `TH-03-process-baseline.png` |
| 02 — Process review | `TH-04-process-commandline-review.png` |
| 03 — File discovery | `TH-05-file-discovery.png` |
| 04 — Credential discovery | `TH-06-credential-discovery.png` |
| 05 — Network discovery | `TH-07-network-discovery.png` |
| 06 — Run-key persistence | `TH-08-registry-runkey.png` |
| 07 — Collection/staging | `TH-09-collection-staging.png` |
| 08 — Potential exfiltration | `TH-10-potential-exfiltration.png` |
| 09 — Correlated timeline | `TH-11-correlated-timeline.png` |
| Detection validation | `TH-12-detection-validation.png` |

### Detection screenshot placeholders

- `DET-01-multibehavior-results.png`
- `DET-02-expanded-event.png`
- `DET-03-process-ancestry.png`
- `DET-04-validation.png`

## G. Tailscale — when deferred validation resumes

49. Tailscale status on Kali.
50. Tailscale status on Windows Server.
51. Tailscale status on Ubuntu.
52. Successful peer connectivity tests in each required direction.

## Existing 24-image archive

See [Screenshot Archive](screenshots/README.md) for the exact 24 filenames and their destination folders. The archive's image files still need to be committed; the README entries are not substitutes for the actual image files.

## Evidence handling

- Capture 3–5 screenshots per batch and identify the item numbers.
- If a requested screen does not exist or a command fails, retain the exact error.
- Do not publish passwords, authentication keys, one-time tokens, browser credential databases, recovered credentials, or unredacted personal data.
- A screenshot is supporting evidence, not proof that an entire component is validated. Pair UI evidence with command output or a Splunk search where appropriate.
