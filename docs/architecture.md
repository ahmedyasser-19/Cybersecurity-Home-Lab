# SOC Lab Architecture

## Purpose

The environment provides a small, evidence-driven SOC workflow for endpoint telemetry collection, SIEM investigation, threat hunting, IOC correlation, and detection engineering. Attack scenarios are documented independently under case studies.

## Logical components

1. **Kali Linux** — authorized adversary-emulation host running MITRE Caldera.
2. **Windows Server 2019** — single monitored endpoint and lab target.
3. **Ubuntu 24.04** — SIEM host running Splunk Enterprise.
4. **Splunk Universal Forwarder** — transports selected Windows event channels to Splunk.

## Telemetry flow

```text
[Kali Linux / MITRE Caldera]
          |
          | Authorized lab emulation
          v
[Windows Server 2019 - Monitored Endpoint]
          |
          +--> Sysmon Operational
          +--> Windows Security
          +--> Windows System
          +--> Windows Application
          |
          v
[Splunk Universal Forwarder]
          |
          | TCP forwarding (configured receiver)
          v
[Ubuntu 24.04 / Splunk Enterprise]
          |
          v
[Telemetry validation | Threat hunting | IOC correlation]
          |
          v
[Detection engineering | SOC investigation | Case reporting]
```

## Telemetry design

The current Windows collection baseline is:

- `WinEventLog://Microsoft-Windows-Sysmon/Operational`
- `WinEventLog://Security`
- `WinEventLog://System`
- `WinEventLog://Application`

PowerShell Operational is not part of the approved collection baseline. Do not add Event ID 4104 or PowerShell channel dependencies to the current hunting design.

Sysmon is installed on the Windows target and Sysmon Operational events have been observed in Splunk. The active Sysmon configuration determines which event types are generated. Verify event IDs, field extraction, host identity, and time range before using a source in an investigation.

## Splunk deployment

- Splunk Enterprise 10.9.0.3 is installed natively on Ubuntu.
- Docker is not part of the approved current deployment.
- Windows Server runs Splunk Universal Forwarder.
- The expected Splunk receiver port is TCP 9997; verify the live listener and effective forwarder destination before changing configuration.
- Splunk Web uses TCP 8000. Management TCP 8089 must remain restricted.

## Network notes

Previously observed Ubuntu addresses:
- ens33: 192.168.142.128/24
- ens37: 192.168.90.20/24

These are historical observations, not guaranteed current values. Confirm addresses before using them in configuration.

Tailscale is installed on the three lab systems. Remaining authentication, membership, and end-to-end validation are deferred; Tailscale is not assumed to be the forwarding path until routing and receiver connectivity prove that.

## Explicitly unconfirmed

- Current effective Universal Forwarder inputs and outputs.
- Whether all four baseline channels remain enabled and readable by the forwarder.
- Active Sysmon configuration and exact event ID coverage.
- Current receiver destination and TCP 9997 reachability.
- Current event ingestion, field extraction, and timestamp quality.
- Exact Caldera ability outcomes for each case study.

Do not infer coverage from installation status alone. No Active Directory or DNS role is assumed on Windows Server.
