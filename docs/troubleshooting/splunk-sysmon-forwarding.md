# Splunk Universal Forwarder: Sysmon Channel Access Troubleshooting

## Purpose

This runbook records the lab troubleshooting performed when the Windows Splunk Universal Forwarder could not subscribe to the Sysmon Operational event channel. It documents the observed fix and the evidence collected. It is not, by itself, an approval to change the repository's telemetry architecture: the current project scope documents Sysmon as excluded from the approved telemetry design. Reconcile that design decision before treating Sysmon as a permanent production/lab collection source.

## Environment observed during this test

- Windows Server lab target with Sysmon installed.
- Splunk Universal Forwarder 10.9.0.3.
- Splunk Enterprise 10.9.0.3 on Ubuntu.
- Windows Event Log channel: `Microsoft-Windows-Sysmon/Operational`.
- Forwarder service identity: `NT SERVICE\SplunkForwarder`.
- Receiver port: TCP 9997.

Do not publish real Tailscale addresses, credentials, tokens, or raw sensitive event data in screenshots or configuration files.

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

## 2. Back up the existing channel descriptor

Before changing channel permissions:

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml |
    Out-File "$env:USERPROFILE\Desktop\Sysmon-channel-before.xml" -Encoding utf8
```

Keep this backup outside the repository unless it has been reviewed and sanitized. It represents the original machine's configuration.

## 3. Inspect the existing channel access descriptor

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml
```

Find the `channelAccess` attribute. Preserve the existing owner, group, and every existing ACE. Add only a read ACE for the resolved Splunk Forwarder service SID:

```text
(A;;0x1;;;<FORWARDER_SERVICE_SID>)
```

In this SDDL ACE, `0x1` is the read access mask used in this lab change. Do not replace the entire descriptor with a generic example: the original descriptor can differ between systems.

### Descriptor used in this lab

The observed original descriptor was:

```text
O:BAG:SYD:(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x1;;;BO)(A;;0x1;;;SO)(A;;0x1;;;S-1-5-32-573)
```

The resolved Forwarder service SID on this lab machine was:

```text
S-1-5-80-972488765-139171986-783781252-3188962990-3730692313
```

The descriptor was updated by appending the service read ACE while retaining all existing ACEs:

```powershell
wevtutil sl "Microsoft-Windows-Sysmon/Operational" /ca:"O:BAG:SYD:(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x1;;;BO)(A;;0x1;;;SO)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-80-972488765-139171986-783781252-3188962990-3730692313)"
```

This exact descriptor is specific to the observed lab machine. On another machine, first inspect and preserve that machine's own descriptor and use its resolved service SID.

## 4. Verify the descriptor

```powershell
wevtutil gl "Microsoft-Windows-Sysmon/Operational" /f:xml
```

Confirm that:
- The channel remains enabled.
- The original ACEs are still present.
- The Forwarder service SID appears in the descriptor with the read ACE.

The lab verification output showed the new SID in `channelAccess`.

## 5. Restart the Universal Forwarder

Run from elevated PowerShell:

```powershell
Restart-Service SplunkForwarder
Get-Service SplunkForwarder
```

Expected service state: `Running`.

## 6. Check the Forwarder log after restart

```powershell
Get-Content "C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log" -Tail 80 |
    Select-String -Pattern "Sysmon|WinEventLog|errorCode=5|subscribeToEvtChannel"
```

In this lab, the last 80 lines returned no matching Sysmon subscription or Access Denied messages after the restart. Older matches elsewhere in the log were dated before the restart; do not mistake historical errors for current failures. For rigorous validation, correlate log timestamps with the actual service restart time.

## 7. Confirm local Sysmon events

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 3 |
    Select-Object TimeCreated, Id, ProviderName
```

The lab returned local Sysmon events from provider `Microsoft-Windows-Sysmon`, including Event IDs 1 and 5. This confirms local event generation, not forwarding by itself.

A separate `eventcreate` test was also run against the Application log. That test validates Application event creation only; it is not a Sysmon test.

## 8. Confirm ingestion in Splunk

Start with a broad search using the observed source rather than guessing the host or sourcetype:

```spl
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by host sourcetype
```

Observed lab result:
- 8,451 matching events in the selected time window.
- Host: `WIN-RD8SB8QMKN`.
- Sourcetype: `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`.

Then inventory the event IDs actually present:

```spl
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by EventCode
| sort EventCode
```

Use the actual host, source, sourcetype, and time range shown by Splunk. A search returning zero events can be caused by a mismatched host value, sourcetype, source, index, or time range; first run the broad source-based inventory above.

## Validation outcome and limitations

| Check | Observed result |
|---|---|
| Sysmon channel enabled | Confirmed |
| Sysmon events present locally | Confirmed; Event IDs 1 and 5 observed |
| Forwarder service identity | Confirmed as `NT SERVICE\SplunkForwarder` |
| Service SID resolved | Confirmed |
| Channel read ACE added and visible | Confirmed |
| Forwarder service after restart | Running |
| Recent Forwarder log tail | No matching Sysmon subscription / errorCode 5 messages in the inspected last 80 lines |
| Sysmon source visible in Splunk | Confirmed |
| Sysmon event inventory | Pending; run the EventCode statistics search above and record its output |

The 8,451-event search result confirms that events matching the Sysmon source were present in Splunk during the selected time window. It does not, on its own, prove that every Sysmon event ID is collected or that the configuration is suitable for the planned detection use cases.

## Evidence still to capture

- Sanitized screenshot of the Forwarder service state.
- Sanitized channel descriptor showing the service SID read ACE.
- Sanitized Forwarder log excerpt with timestamps after restart.
- Splunk result showing counts by host and sourcetype.
- Splunk EventCode inventory and selected time range.
- Architecture decision recording whether Sysmon is now approved for ongoing collection.

## Security and change-control notes

- Grant only the minimum read permission required.
- Preserve the original channel descriptor and retain the backup securely.
- Do not disable Windows Firewall or Defender as a troubleshooting shortcut.
- Do not publish credentials, tokens, private keys, browser credential stores, or raw sensitive event payloads.
- Do not mark telemetry coverage complete until the required Event IDs are inventoried and tested against the project's use cases.
