# Splunk Universal Forwarder: Sysmon Channel Access Troubleshooting

## Purpose

This runbook records the lab troubleshooting performed when the Windows Splunk Universal Forwarder could not subscribe to the Sysmon Operational event channel. It documents the observed fix and the evidence collected. Sysmon is part of the approved Windows telemetry baseline; this runbook explains the channel-permission issue, not a change to the architecture.

## Environment observed during this test

- Windows Server lab target with Sysmon installed.
- Splunk Universal Forwarder 10.9.0.3.
- Splunk Enterprise 10.9.0.3 on Ubuntu.
- Windows Event Log channel: `Microsoft-Windows-Sysmon/Operational`.
- Forwarder service identity: `NT SERVICE\SplunkForwarder`.
- Receiver port: TCP 9997.

Do not publish real Tailscale addresses, credentials, tokens, or raw sensitive event data.

## Symptom

The Forwarder log contained:

```text
Could not subscribe to Windows Event Log channel 'Microsoft-Windows-Sysmon/Operational'
Init failed, unable to subscribe to Windows Event Log channel 'Microsoft-Windows-Sysmon/Operational': errorCode=5
```

Windows error code 5 indicates Access Denied. The channel was enabled and contained Sysmon events locally, but the Forwarder service identity did not have read permission in the channel's access descriptor.

## 1. Confirm the Forwarder service identity and resolve its SID

Run PowerShell as Administrator on the Windows target:

```powershell
Get-CimInstance Win32_Service -Filter "Name='SplunkForwarder'" |
    Select-Object Name, State, StartName

([System.Security.Principal.NTAccount]"NT SERVICE\SplunkForwarder").Translate(
    [System.Security.Principal.SecurityIdentifier]
).Value
```

Record the returned service SID. Do not assume it is identical across unrelated service identities or systems.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-01-forwarder-service-identity.png`

## 2. Back up the existing channel descriptor

Before changing channel permissions:

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml |
    Out-File "$env:USERPROFILE\Desktop\Sysmon-channel-before.xml" -Encoding utf8
```

Keep this backup outside the repository unless it has been reviewed and sanitized. It represents the original machine's configuration.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-02-original-channel-descriptor.png`

## 3. Inspect and update the channel access descriptor

Inspect the existing descriptor:

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml
```

Preserve the existing owner, group, and every existing ACE. Add only a read ACE for the resolved Splunk Forwarder service SID:

```text
(A;;0x1;;;<FORWARDER_SERVICE_SID>)
```

The lab's observed original descriptor was:

```text
O:BAG:SYD:(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x1;;;BO)(A;;0x1;;;SO)(A;;0x1;;;S-1-5-32-573)
```

The resolved Forwarder service SID on that lab machine was:

```text
S-1-5-80-972488765-139171986-783781252-3188962990-3730692313
```

The descriptor was updated by appending the service read ACE while retaining all existing ACEs:

```powershell
wevtutil sl "Microsoft-Windows-Sysmon/Operational" /ca:"O:BAG:SYD:(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x1;;;BO)(A;;0x1;;;SO)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-80-972488765-139171986-783781252-3188962990-3730692313)"
```

This exact descriptor is specific to the observed lab machine. On another machine, inspect and preserve that machine's own descriptor and use its resolved service SID.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-03-updated-channel-descriptor.png`

## 4. Verify the descriptor

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml
```

Confirm the channel remains enabled, the original ACEs remain present, and the Forwarder service SID appears with the read ACE.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-04-descriptor-verification.png`

## 5. Restart the Universal Forwarder

Run from elevated PowerShell:

```powershell
Restart-Service SplunkForwarder
Get-Service SplunkForwarder
```

Expected service state: Running.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-05-forwarder-restarted.png`

## 6. Check the Forwarder log after restart

```powershell
Get-Content "C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log" -Tail 80 |
    Select-String -Pattern "Sysmon|WinEventLog|errorCode=5|subscribeToEvtChannel"
```

In this lab, the last 80 lines returned no matching Sysmon subscription or Access Denied messages after the restart. Older matches elsewhere in the log were dated before the restart; do not mistake historical errors for current failures. Correlate log timestamps with the actual service restart time.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-06-forwarder-log-after-restart.png`

## 7. Confirm local Sysmon events

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 3 |
    Select-Object TimeCreated, Id, ProviderName
```

The lab returned local Sysmon events from provider Microsoft-Windows-Sysmon, including Event IDs 1 and 5. This confirms local event generation, not forwarding by itself. A separate eventcreate test against Application validates Application event creation only; it is not a Sysmon test.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-07-local-sysmon-events.png`

## 8. Confirm ingestion in Splunk

Start with the observed source:

```spl
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by host sourcetype
```

Observed lab result:
- 8,451 matching events in the selected time window.
- Host: `WIN-RD8SB8QMKN`.
- Sourcetype: `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`.

Inventory event IDs:

```spl
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by EventCode
| sort EventCode
```

Use the actual host, source, sourcetype, index, and time range shown by Splunk.

**Evidence placeholder:**  
`docs/evidence/screenshots/troubleshooting/TRB-08-sysmon-ingestion-in-splunk.png`

## Validation outcome and limitations

| Check | Observed result |
|---|---|
| Sysmon channel enabled | Confirmed |
| Sysmon events present locally | Confirmed; Event IDs 1 and 5 observed |
| Forwarder service identity | Confirmed as `NT SERVICE\SplunkForwarder` |
| Service SID resolved | Confirmed |
| Channel read ACE added and visible | Confirmed |
| Forwarder service after restart | Running |
| Recent Forwarder log tail | No matching Sysmon subscription / errorCode 5 messages in inspected last 80 lines |
| Sysmon source visible in Splunk | Confirmed |
| Sysmon event inventory | Pending; run EventCode statistics search and record output |

The 8,451-event search result confirms that events matching the Sysmon source were present in Splunk during the selected time window. It does not prove every Sysmon event ID is collected or that the configuration is suitable for every detection use case.

## Security and change-control notes

- Grant only the minimum read permission required.
- Preserve the original channel descriptor and retain the backup securely.
- Keep Windows Firewall and Microsoft Defender enabled; do not disable them as a troubleshooting shortcut.
- Do not publish credentials, tokens, private keys, browser credential stores, or raw sensitive event payloads.
- Do not mark telemetry coverage complete until required Event IDs are inventoried and tested.

## Evidence index

- `TRB-01-forwarder-service-identity.png`
- `TRB-02-original-channel-descriptor.png`
- `TRB-03-updated-channel-descriptor.png`
- `TRB-04-descriptor-verification.png`
- `TRB-05-forwarder-restarted.png`
- `TRB-06-forwarder-log-after-restart.png`
- `TRB-07-local-sysmon-events.png`
- `TRB-08-sysmon-ingestion-in-splunk.png`
