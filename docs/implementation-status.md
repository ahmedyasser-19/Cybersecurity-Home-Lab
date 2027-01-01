# Implementation Status

This document is the source of truth for what is known to be implemented versus what still requires validation.

## Confirmed or reported as installed

| Item | Status | Evidence / note |
|---|---|---|
| Ubuntu 24.04.3 LTS VM | Installed | OS version was observed in terminal output |
| Ubuntu host-only interface | Configured | ens37 was observed as 192.168.90.20/24 |
| Ubuntu internet connectivity | Tested successfully at the time | Ping to 8.8.8.8 succeeded |
| Splunk Enterprise 10.9.0.3 | Package installed | dpkg reported `install ok installed`; /opt/splunk exists |
| Tailscale on lab systems | Installed | Installation reported on Kali, Windows Server, and Ubuntu |
| Sysmon on Windows target | Installed | Installation reported by the project owner |

## In progress / requires validation

| Work item | Current status | Required proof |
|---|---|---|
| Splunk first-run acceptance and startup | Requires confirmation | Successful startup and `splunk status` output |
| Splunk Web access | Requires confirmation | Browser access to the configured management interface |
| Splunk receiving configuration | Requires confirmation | Receiving port enabled and listener verified |
| Windows Universal Forwarder | Configuration / validation in progress | Service status, inputs, outputs, and connection evidence |
| Windows event collection | Requires confirmation | Expected Windows Event Log channels visible in Splunk |
| Sysmon event collection | Requires confirmation | Sysmon Operational events visible and correctly indexed |
| Search-time field extraction and timestamps | Requires confirmation | Representative events with correct fields and event time |
| Telemetry correlation | Pending | Correlated events from more than one relevant source |
| Detection use cases and IOC workflow | Pending | Reproducible searches and documented test evidence |

## Deferred

- Remaining Phase 1 network and Tailscale validation is deferred by project decision.
- Deferral does not mean the phase is complete or Tailscale has been cancelled.

## Architecture constraints

- Keep the current native Splunk installation; do not migrate to Docker without approval.
- Do not add technologies merely because they are popular.
- Do not assume Active Directory or DNS roles on the Windows Server.
- Do not mark any pending item complete without evidence.

## Update procedure

For each completed task, record:
1. Date of validation.
2. Exact command or test performed.
3. Expected result.
4. Actual result.
5. Evidence filename or screenshot reference.
6. Any remaining limitation.
