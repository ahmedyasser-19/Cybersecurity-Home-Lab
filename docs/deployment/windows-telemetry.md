# Windows Telemetry Deployment for Infostealer Hunting

## Purpose

Configure the existing Splunk Universal Forwarder to collect the Windows-native telemetry required by the infostealer hunt. This guide intentionally excludes Sysmon. It does not install additional telemetry products.

The supplied deployment guide previously included a Sysmon input stanza. That stanza is not part of the approved design and must not be copied into the live configuration.

## 1. Confirm the forwarder installation

Run PowerShell as Administrator on the Windows Server target:

```powershell
Get-Service SplunkForwarder
$UF = 'C:\Program Files\SplunkUniversalForwarder'
Test-Path "$UF\bin\splunk.exe"
Test-Path "$UF\etc\system\local\inputs.conf"
Test-Path "$UF\etc\system\local\outputs.conf"
```

Record the actual results. A missing local file is not automatically an error: configuration may be supplied by another app directory or deployment method. Inspect the effective configuration before creating or replacing files.

## 2. Inspect the existing configuration first

```powershell
Get-Content "$UF\etc\system\local\inputs.conf" -ErrorAction SilentlyContinue
Get-Content "$UF\etc\system\local\outputs.conf" -ErrorAction SilentlyContinue
& "$UF\bin\splunk.exe" btool inputs list --debug
& "$UF\bin\splunk.exe" btool outputs list --debug
```

Do not overwrite existing stanzas. Check for duplicate or conflicting inputs and forwarding groups. Redact server addresses or other sensitive details before publishing screenshots.

## 3. Windows Event Log inputs

If the effective inputs do not already collect these channels, use the following as a minimal example in:

`C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`

```ini
[WinEventLog://Application]
disabled = 0
index = main

[WinEventLog://System]
disabled = 0
index = main

[WinEventLog://Security]
disabled = 0
index = main

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
renderXml = 1
index = main
```

This example uses the `main` index only as a placeholder/default. Confirm the index exists and is the intended destination before applying it. If the current deployment uses another index, preserve that approved choice.

PowerShell Operational is useful only if the relevant logging policy is enabled. Script Block Logging is required for Event ID 4104 visibility; collecting the channel alone does not enable that policy.

## 4. Validate audit policy on Windows

Run from elevated PowerShell:

```powershell
auditpol /get /subcategory:"Process Creation"
auditpol /get /subcategory:"File System"
auditpol /get /subcategory:"Filtering Platform Connection"
```

For Security Event ID 4688, enable Process Creation auditing through Local Security Policy or the applicable policy management. To include command lines, enable:

`Computer Configuration > Administrative Templates > System > Audit Process Creation > Include command line in process creation events`

For Event ID 4663, Object Access auditing and a suitable SACL on the specific test file or directory are both required. Do not enable broad auditing across the whole disk; it can generate excessive events and noise.

For Event ID 5156, Filtering Platform Connection auditing must be enabled. This may be high volume; enable it only if the lab needs this network evidence and monitor disk/index impact.

Do not enable all optional audit categories blindly. Apply the minimum required for the planned test and document the change.

## 5. Validate forwarding

On Windows, elevated PowerShell:

```powershell
Get-Service SplunkForwarder
Test-NetConnection <UBUNTU_SPLUNK_IP> -Port 9997
& "$UF\bin\splunk.exe" list forward-server
```

Expected:
- Service state is Running.
- TCP test to the configured Splunk receiver succeeds.
- The intended receiver appears active.

On Ubuntu, confirm the receiver is listening:

```bash
sudo ss -lntp | grep ':9997'
```

Do not expose the management port 8089 to untrusted networks. Permit forwarding only from authorized lab endpoints.

## 6. Validate data in Splunk

Start broad and use the actual host, index, source, and sourcetype values returned by the environment:

```spl
index=* earliest=-30m
| stats count by host source sourcetype
| sort - count
```

Inspect Windows Security event coverage:

```spl
index=* earliest=-24h
| search EventCode=4688 OR EventCode=4663 OR EventCode=5156
| stats count by host sourcetype EventCode
| sort host EventCode
```

Inspect PowerShell Operational coverage:

```spl
index=* earliest=-24h EventCode=4104
| stats count by host sourcetype
```

If searches return no events, check the time range, actual sourcetype, index, channel subscription, audit policy, forwarder permissions, and forwarder logs. Do not conclude that the behavior did not occur solely because the event is absent.

## 7. Restart only after reviewing changes

If configuration was changed, first validate syntax and effective settings. Then restart the forwarder from elevated PowerShell:

```powershell
& "$UF\bin\splunk.exe" restart
Get-Service SplunkForwarder
```

Do not restart or change collection settings while the Splunk server is in a disk-pressure/indexing-paused state without first resolving and validating server capacity.

## 8. Evidence to capture

- Forwarder service state and version.
- Redacted effective `btool inputs list --debug` and `btool outputs list --debug`.
- Audit policy output for the event sources actually used.
- Receiver reachability and active forwarding status.
- Splunk search results showing host, source, sourcetype, and event IDs.
- A benign test event and its arrival in Splunk.
- Any unavailable event source and the reason it is unavailable.

Never commit browser credential databases, passwords, tokens, private keys, or raw sensitive event data.
