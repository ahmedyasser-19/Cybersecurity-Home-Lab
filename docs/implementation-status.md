# Implementation Status

This document separates known implementation from work that still requires validation.

## Confirmed or reported as installed

| Item | Status | Evidence / note |
|---|---|---|
| Ubuntu 24.04.3 LTS VM | Installed | Previously observed in terminal output |
| Splunk Enterprise 10.9.0.3 | Package installed | dpkg reported install ok installed; /opt/splunk exists |
| Tailscale | Installed on lab systems | Installation reported on Kali, Windows Server, and Ubuntu |
| Splunk Universal Forwarder | Reported installed on Windows | Current service and configuration still require review |
| MITRE Caldera | Used for lab activity | Infostealer operation details must be reconciled with its operation report |

## Scope decision

- The only attack scenario in the current project scope is **infostealer-style access to stored browser credentials**.
- Ransomware and brute-force scenarios are out of scope for this repository's current implementation plan.
- Sysmon is not part of the approved current telemetry design.
- No credential theft, decryption, or successful exfiltration is claimed without direct evidence.
- Browser-store mapping is T1555.003 only if the operation targets browser credential stores. If it targets Windows Credential Manager, reassess the mapping rather than assuming .003.

## In progress / requires validation

| Work item | Status | Required proof |
|---|---|---|
| Splunk startup and Web access | Requires confirmation | Service status and browser access |
| Splunk receiving configuration | Requires confirmation | Listener and receiver configuration |
| Universal Forwarder | Requires validation | Service status and effective inputs/outputs |
| Windows Security 4688 | Requires validation | Audit policy enabled and matching events searchable; confirm command-line field |
| Windows Security 4663 | Requires validation | Object Access policy, SACL on relevant test files, and matching event |
| Windows Security 5156 | Optional / requires validation | Filtering Platform auditing and matching connection event |
| PowerShell 4104 | Optional / requires validation | Script Block Logging policy and searchable events |
| Infostealer operation | Requires evidence review | Caldera operation report with per-ability status and timestamps |
| Threat hunting | Pending | Reproducible searches against verified event sources |
| IOC correlation | Pending | Evidence-backed process, file, account, and network context |
| Detection rule | Pending | Positive and benign tests, documented false positives and limitations |

## Deferred

- Remaining Phase 1 network and Tailscale validation is deferred by project decision.
- Deferral does not mean the phase is complete or Tailscale is cancelled.

## Architecture constraints

- Keep native Splunk Enterprise; do not migrate to Docker without approval.
- Do not add Sysmon or other telemetry products without an explicit design decision.
- Do not assume Active Directory or DNS roles on Windows Server.
- Do not mark a hunt or detection validated without evidence.

## Update procedure

For each completed task, record:
1. Validation date.
2. Exact command or search performed.
3. Expected result.
4. Actual result.
5. Evidence filename or screenshot.
6. Remaining limitations.
