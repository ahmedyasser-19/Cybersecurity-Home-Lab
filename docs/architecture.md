# Lab Architecture

## Logical components

The current lab is organized around three virtual machines:

1. **Kali Linux** — generates authorized test activity.
2. **Windows Server** — acts as the Windows target. Sysmon installation has been reported.
3. **Ubuntu 24.04** — hosts Splunk Enterprise and serves as the central log analysis system.

The intended telemetry path is:

```text
[Kali Linux]
     |
     | Authorized lab activity
     v
[Windows Server - Target]
     |
     | Windows Event Logs / Sysmon events
     v
[Splunk Universal Forwarder]
     |
     | Forwarded events (transport configuration to be validated)
     v
[Ubuntu 24.04 - Splunk Enterprise]
     |
     v
[Search, correlation, detections, investigations]
```

Tailscale is installed on the lab systems according to the project notes. Its operational status and end-to-end connectivity have not yet been validated, so it is not represented as a confirmed working transport path.

## Known Ubuntu network configuration

The Ubuntu VM has been observed with:

| Interface | Address | Purpose / status |
|---|---|---|
| ens33 | 192.168.142.128/24 | DHCP-connected interface |
| ens37 | 192.168.90.20/24 | Manually configured host-only interface |
| docker0 | 172.17.0.1/16 | Docker bridge; observed down |

These values are a recorded snapshot, not a guarantee that addresses will remain unchanged. Confirm the current addresses before changing forwarding destinations or firewall rules.

## Splunk deployment decision

- Splunk Enterprise is installed natively from a Debian package on Ubuntu.
- Docker is not part of the approved current deployment.
- The Ubuntu VM is the Splunk server/manager.
- The Windows target is intended to run the Universal Forwarder.

## Explicitly unconfirmed items

- Successful Tailscale authentication and tailnet membership.
- End-to-end reachability between all lab VMs.
- The final Splunk receiving port and Windows forwarder destination.
- Complete Windows Event Log and Sysmon input configuration.
- Successful ingestion, parsing, and timestamp validation in Splunk.
- Any Active Directory or DNS role on the Windows Server.

Do not infer these items from installation status alone.
