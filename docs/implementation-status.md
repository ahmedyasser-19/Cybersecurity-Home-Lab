# SOC Lab Implementation Status

This document separates confirmed implementation from work that still requires validation. Status is evidence-based and should be updated after each test.

## Environment inventory

| Component | Status | Evidence / limitation |
|---|---|---|
| Ubuntu 24.04.3 LTS VM | Installed | Previously observed in terminal output |
| Splunk Enterprise 10.9.0.3 | Package installed; service observed running | dpkg reported install ok installed; later status output showed splunkd running |
| Splunk Web | Accessible | Successful login and home/search interface screenshots |
| Tailscale | Installed on Kali, Windows Server, and Ubuntu | Admin Machines screenshot showed three connected devices at capture time; ongoing peer tests remain separate validation |
| Splunk Universal Forwarder | Installed on Windows | Service and data arrival observed; effective inputs/outputs still require review |
| Sysmon | Installed on Windows; telemetry observed | Splunk search showed Microsoft-Windows-Sysmon/Operational events |
| MITRE Caldera | Used for lab activity | Agent/operation evidence should be attached to the relevant case study |

## Approved telemetry baseline

| Source | Purpose | Current status |
|---|---|---|
| Sysmon Operational | Process, file, network, registry, and other endpoint telemetry according to active config | Events observed in Splunk; event coverage/configuration needs inventory |
| Windows Security | Authentication, audit, and security events | A small number of events observed; audit coverage requires review |
| Windows System | OS and service events | Events observed in Splunk |
| Windows Application | Application events | Events observed in Splunk |
| PowerShell Operational | Script-block logging | Not in the current collection baseline; do not add as a required source |

## SOC capabilities

| Capability | Status | Required proof |
|---|---|---|
| Splunk startup and Web access | Observed working | Retain service and UI evidence |
| Windows event ingestion | Observed working | Fresh event search with host/source/sourcetype and time range |
| Sysmon ingestion | Observed working | Search results show Sysmon Operational events; retain representative event details |
| Forwarder configuration review | Pending | Effective inputs/outputs from btool, including source file paths |
| Telemetry inventory | In progress | Counts by host, source, sourcetype, and Sysmon EventCode |
| Threat hunting | In progress | Reproducible searches, baseline, pivots, and documented findings |
| IOC correlation | Pending formal case record | IOC source, context, confidence, and cross-source search results |
| Detection validation | Pending | Positive and benign tests, false positives, limitations |
| Caldera agent/operation evidence | Requires case-level review | Agent check-in and per-ability results |

## Case studies

- Infostealer investigation is maintained separately in `docs/case-studies/infostealer/`.
- Do not make a case study's attack-specific scope a global platform requirement.
- Do not claim credential access, decryption, or successful transfer without direct evidence.

## Deferred

- Remaining Phase 1 network and Tailscale validation is deferred by project decision.
- Deferral does not mean the phase is complete or Tailscale is cancelled.
- Revalidate current peer membership and required application ports before relying on the overlay.

## Architecture constraints

- Keep native Splunk Enterprise; do not migrate to Docker without approval.
- Sysmon is part of the approved current Windows telemetry baseline.
- Do not add PowerShell Operational collection as a dependency unless the architecture is explicitly revised.
- Do not assume Active Directory or DNS roles on Windows Server.

## Update procedure

For each completed task, record:
1. Validation date and time.
2. Exact command or Splunk search performed.
3. Expected result.
4. Actual result.
5. Evidence filename or screenshot.
6. Remaining limitations and follow-up owner/status.
