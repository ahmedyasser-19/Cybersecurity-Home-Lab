# Cybersecurity Home Lab

An evidence-driven cybersecurity home lab focused on one scenario: **infostealer-style access to stored browser credentials**, telemetry validation, threat hunting, IOC correlation, and SOC investigation.

## Project scope

- Generate controlled infostealer-like activity on the Windows Server lab target using MITRE Caldera.
- Collect available Windows telemetry and forward it to Splunk Enterprise.
- Hunt for suspicious access to browser credential stores and related staging or network activity.
- Correlate endpoint events and IOCs, document findings, and develop a focused detection.
- Do not claim credential theft or successful data transfer without evidence of the outcome.

## Current lab components

| Component | Role | Current known state |
|---|---|---|
| Kali Linux VM | Caldera / authorized activity host | Present; scenario evidence must be checked against the operation report |
| Windows Server VM | Single lab target | Present; Windows Security telemetry is the planned non-Sysmon source |
| Ubuntu 24.04 VM | Splunk server | Splunk Enterprise 10.9.0.3 installed natively |
| Splunk Universal Forwarder | Windows event forwarding | Installed; effective inputs, outputs, and current ingestion require validation |
| Tailscale | Private connectivity overlay | Installed on lab systems; remaining validation is deferred |

**Telemetry decision:** Sysmon is not part of the current approved design. Hunting must use Windows-native event sources that are actually enabled and ingested. Missing event types must be recorded as coverage gaps, not treated as proof that activity did not occur.

## Threat hunting workflow

1. Validate host, index, source, sourcetype, time range, and available Windows event IDs.
2. Establish a baseline for process creation and normal browser activity.
3. Hunt for process command lines and file access involving browser credential stores.
4. Correlate credential-store references with file access, staging, and network context where available.
5. Extract and search IOCs; document confidence and limitations.
6. Convert only evidence-backed behavior into a tested detection.

See [Threat hunting – Infostealer](docs/threat-hunting.md).

## Project documentation

- [Architecture](docs/architecture.md)
- [Implementation status](docs/implementation-status.md)
- [Evidence and validation checklist](docs/evidence-checklist.md)
- [Detection engineering](docs/detection-engineering.md)
- [Threat hunting – Infostealer](docs/threat-hunting.md)
- [Complete home lab installation runbook](docs/deployment/home-lab-installation.md)
- [Windows telemetry deployment](docs/deployment/windows-telemetry.md)
- [Windows Server preparation: VMware Tools, Tailscale, Chrome, Caldera agent, and Splunk forwarding](docs/deployment/windows-server-preparation.md)
- [Screenshot evidence request](docs/evidence/screenshot-checklist.md)

## Working principles

1. Preserve approved architecture; do not add technologies without an explicit decision.
2. Validate every implementation step and retain evidence.
3. Distinguish installed, configured, tested, and validated.
4. Record unresolved issues and telemetry gaps.
5. Use only authorized, controlled activity on lab systems.

## Disclaimer

This project is for defensive cybersecurity education and testing on systems and networks owned by the project owner or explicitly authorized for assessment.
