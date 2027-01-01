# Lab Architecture

## Logical components

The current lab uses three virtual machines:

1. **Kali Linux** — hosts MITRE Caldera and generates authorized infostealer test activity.
2. **Windows Server** — the single target endpoint.
3. **Ubuntu 24.04** — hosts Splunk Enterprise for centralized search and investigation.

## Telemetry path

```text
[Kali Linux / MITRE Caldera]
          |
          | Authorized infostealer test operation
          v
[Windows Server - Target]
          |
          | Enabled Windows Event Log channels
          v
[Splunk Universal Forwarder]
          |
          | Forwarded events
          v
[Ubuntu 24.04 - Splunk Enterprise]
          |
          v
[Threat hunting | IOC correlation | Detection | SOC investigation]
```

## Telemetry design decision

**Sysmon is excluded from the current approved design.** The hunting work must not depend on Sysmon Event IDs, ProcessGuid, or Sysmon-specific sourcetypes.

Candidate native Windows sources for the infostealer investigation, subject to configuration and ingestion validation:

- **Security 4688** — process creation; command-line visibility requires the relevant audit policy and command-line inclusion setting.
- **Security 4663** — object access; requires Object Access auditing and an appropriate SACL on the target files. It is not automatically generated for every file.
- **Security 5156** — Windows Filtering Platform permitted connection; requires the relevant Filtering Platform auditing and can be high volume.
- **PowerShell Operational 4104** — script-block content, only if the relevant PowerShell logging policy is enabled and the channel is collected.

These are candidate sources, not confirmed current coverage. Verify actual event arrival and fields in Splunk before relying on a hunt.

## Splunk deployment

- Splunk Enterprise 10.9.0.3 is installed natively on Ubuntu.
- Docker is not part of the approved current deployment.
- Windows Server is intended to run Splunk Universal Forwarder.
- Confirm the actual receiver address, port, inputs, outputs, index, and sourcetype from the live configuration before changing anything.

## Network notes

Previously observed Ubuntu addresses:
- ens33: 192.168.142.128/24
- ens37: 192.168.90.20/24

These are historical observations, not guaranteed current values. Confirm addresses before using them in configuration.

Tailscale is installed on lab systems. Remaining authentication, membership, and end-to-end validation are deferred; it is not assumed to be the forwarding path.

## Explicitly unconfirmed

- Current Windows audit policy and command-line process auditing.
- Whether Security 4663 or 5156 auditing is configured.
- Whether PowerShell 4104 is enabled and collected.
- Effective Universal Forwarder inputs and outputs.
- Current event ingestion, field extraction, and timestamp quality.
- Exact Caldera ability outcomes for the infostealer operation.

Do not infer coverage from installation status alone. No Active Directory or DNS role is assumed on Windows Server.
