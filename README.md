# SOC Home Lab

An evidence-driven Security Operations Center (SOC) home lab built to demonstrate endpoint telemetry collection, centralized SIEM operations, threat hunting, IOC analysis, detection engineering, and incident investigation.

## Mission and objectives

- Operate a small multi-VM SOC environment using Kali Linux, Windows Server, and Ubuntu.
- Collect endpoint telemetry from Windows using Sysmon and Windows Event Logs.
- Forward endpoint events to Splunk Enterprise for search, analysis, and investigation.
- Use MITRE Caldera for controlled adversary emulation on the lab target.
- Build repeatable hunting workflows, correlate indicators across available sources, and document evidence-backed findings.
- Develop and validate detections with positive and benign test cases.

The repository documents the SOC platform and its operating procedures. Individual attack scenarios are maintained as separate case studies; the platform documentation is not an instruction to execute a particular attack.

## Lab architecture

| Component | SOC role | Current known state |
|---|---|---|
| Kali Linux VM | Adversary emulation / Caldera operator | Present; Caldera operation evidence is maintained separately |
| Windows Server 2019 VM | Monitored endpoint / lab target | Present; Sysmon telemetry is visible in Splunk |
| Ubuntu 24.04 VM | SIEM / log management | Splunk Enterprise 10.9.0.3 installed natively |
| Splunk Universal Forwarder | Endpoint log transport | Installed on Windows; effective configuration and continuous ingestion require periodic validation |
| Tailscale | Private connectivity overlay | Installed on all three lab systems; remaining end-to-end validation is deferred |

## Telemetry baseline

The current Windows telemetry design includes:

- **Sysmon – Microsoft-Windows-Sysmon/Operational**
- **Windows Security**
- **Windows System**
- **Windows Application**

The forwarder baseline is limited to the four channels listed above. PowerShell Operational is not part of the approved baseline.

Sysmon event coverage depends on the active Sysmon configuration. Confirm the event IDs and fields actually arriving in Splunk before relying on them. A missing event is a coverage gap, not proof that the activity did not occur.

## SOC operating model

1. **Platform validation** — verify hosts, services, forwarder configuration, receiver connectivity, and ingestion.
2. **Telemetry assessment** — inventory sources, sourcetypes, event IDs, fields, time coverage, and gaps.
3. **Threat hunting** — establish baselines, investigate suspicious behavior, and preserve the reasoning behind each pivot.
4. **IOC analysis** — extract, normalize, enrich, and search indicators across available telemetry.
5. **Detection engineering** — build focused searches and validate them against positive and benign activity.
6. **Case management** — document scope, evidence, timeline, findings, confidence, impact, and recommendations.

## Case studies

- [Infostealer investigation](docs/case-studies/infostealer/README.md) — a separate, controlled case study for browser credential-store access behavior. It is not the scope or objective of the overall SOC platform.

## Documentation

- [Architecture](docs/architecture.md)
- [Implementation status](docs/implementation-status.md)
- [Evidence and validation checklist](docs/evidence-checklist.md)
- [Detection engineering](docs/detection-engineering.md)
- [SOC threat-hunting methodology](docs/threat-hunting.md)
- [Infostealer behavior correlation detection](docs/detections/infostealer-behavior-correlation.md)
- [Home lab installation and deployment](docs/deployment/home-lab-installation.md)
- [Windows telemetry deployment](docs/deployment/windows-telemetry.md)
- [Windows Server preparation: VMware Tools, Tailscale, Chrome, Caldera agent, and Splunk forwarding](docs/deployment/windows-server-preparation.md)
- [Screenshot evidence index](docs/evidence/screenshot-checklist.md)

## Engineering principles

1. Preserve approved architecture; do not add technologies without an explicit decision.
2. Distinguish installed, configured, tested, and validated.
3. Validate every implementation step and retain evidence.
4. Record unresolved issues, telemetry gaps, and assumptions.
5. Do not claim an attack outcome, credential access, or data transfer without supporting evidence.
6. Keep implementation procedures separate from case-study analysis and future improvements.

## Disclaimer

This repository is for defensive cybersecurity education and controlled testing on systems and networks owned by the project owner or explicitly authorized for assessment.
