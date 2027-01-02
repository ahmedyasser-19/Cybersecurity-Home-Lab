# Windows Telemetry Deployment

## Purpose

Document the existing Windows telemetry pipeline into Splunk. Sysmon is part of the current collection baseline. This guide configures collection only; it does not prescribe or execute an attack scenario.

## 1. Confirm the forwarder installation

Run PowerShell as Administrator on the Windows Server target:

```powershell
Get-Service SplunkForwarder
$UF = 'C:\Program Files\SplunkUniversalForwarder'
Test-Path "$UF\bin\splunk.exe"
Test-Path "$UF\etc\system\local\inputs.conf"
Test-Path "$UF\etc\system\local\outputs.conf"
```

A missing local inputs.conf is not automatically an error: configuration may be supplied by another app directory or deployment method. Inspect effective configuration before creating or replacing files.

## 2. Inspect effective configuration first

```powershell
Get-Content "$UF\etc\system\local\inputs.conf" -ErrorAction SilentlyContinue
Get-Content "$UF\etc\system\local\outputs.conf" -ErrorAction SilentlyContinue
& "$UF\bin\splunk.exe" btool inputs list --debug
& "$UF\bin\splunk.exe" btool outputs list --debug
```

Do not overwrite existing stanzas. Check for duplicate or conflicting inputs and forwarding groups. Preserve the approved receiver and index settings. Redact sensitive addresses before publishing evidence.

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

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
renderXml = 1
index = main
```

This example uses the `main` index as a placeholder. Confirm the index exists and is the intended destination before applying it. If the current deployment uses another index, preserve that approved choice.

**Do not add the PowerShell Operational channel** to this baseline. PowerShell Event ID 4104 is not a dependency for the current SOC hunts.

## 4. Verify Sysmon locally

On Windows, elevated PowerShell:

```powershell
Get-Service Sysmon, Sysmon64 -ErrorAction SilentlyContinue
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 10 |
  Select-Object TimeCreated, Id, ProviderName
```

Service names vary by Sysmon installation. A service query returning no matching name is not sufficient to conclude Sysmon is absent; the event channel and installed binary/configuration should also be inspected.

## 5. Validate forwarding

On Windows, elevated PowerShell:

```powershell
Get-Service SplunkForwarder
Test-NetConnection <UBUNTU_SPLUNK_IP> -Port 9997
& "$UF\bin\splunk.exe" list forward-server
```

Expected:
- Forwarder service is Running.
- TCP test to the configured Splunk receiver succeeds.
- Intended receiver appears active.

On Ubuntu, confirm the receiver is listening:

```bash
sudo ss -lntp | grep ':9997'
```

Keep management port 8089 restricted. Permit forwarding only from authorized lab endpoints.

## 6. Validate data in Splunk

Start with actual host, index, source, sourcetype, and time range values:

```spl
index=* earliest=-30m
| stats count by host source sourcetype
| sort - count
```

Inventory Windows Event IDs:

```spl
index=* host="<WINDOWS_HOST>" earliest=-24h
| stats count by source sourcetype EventCode
| sort source EventCode
```

Inspect Sysmon event coverage:

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-24h
| stats count by EventCode
| sort EventCode
```

If EventCode is not extracted, inspect the raw XML and use the actual field path. Do not assume every Sysmon Event ID is enabled by the active Sysmon configuration.

If no events appear, check the time range, actual sourcetype, index, channel subscription, Sysmon service/configuration, forwarder permissions, receiver, and forwarder logs. Absence of an event is not proof that behavior did not occur.

## 7. Restart only after reviewing changes

If configuration was changed, validate effective settings first, then restart from elevated PowerShell:

```powershell
& "$UF\bin\splunk.exe" restart
Get-Service SplunkForwarder
```

Do not restart or change collection settings while the Splunk server is in a disk-pressure/indexing-paused state without first resolving and validating server capacity.

## 8. Evidence to capture

- Forwarder service state and version.
- Redacted effective `btool inputs list --debug` and `btool outputs list --debug`.
- Sysmon service/channel and active configuration evidence.
- Receiver reachability and active forwarding status.
- Splunk search results showing host, source, sourcetype, and Sysmon EventCode.
- Representative expanded Sysmon event details.
- Any unavailable event source and the reason it is unavailable.

Never commit passwords, tokens, private keys, browser databases, recovered secrets, or raw sensitive event data.
