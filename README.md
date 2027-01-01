# Cybersecurity Home Lab

A practical, evidence-driven cybersecurity home lab for learning attack simulation, telemetry collection, detection engineering, and SOC investigation workflows.

## Lab goals

- Build and validate an isolated lab network.
- Generate controlled security-relevant activity on a Windows target.
- Collect endpoint and network telemetry centrally with Splunk.
- Correlate events across available data sources.
- Develop and document detection use cases, investigation workflows, and indicators of compromise (IOCs).

## Current lab components

| Component | Role | Current known state |
|---|---|---|
| Kali Linux VM | Security testing / activity generation | Present in the lab; detailed validation is pending |
| Windows Server VM | Windows target / victim | Present; Sysmon installation has been reported |
| Ubuntu 24.04 VM | Splunk server / manager | Splunk Enterprise 10.9.0.3 installed using the native Debian package |
| Splunk Universal Forwarder | Windows telemetry forwarding | Installed/configuration work is in progress; data-flow validation is pending |
| Tailscale | Connectivity between lab systems | Installed on lab systems; login, tailnet membership, and end-to-end connectivity still require validation |

> Scope note: The Windows Server VM is documented as the lab target. Active Directory and DNS roles are not assumed.

## Project status

This repository distinguishes confirmed implementation from pending validation. A component is not considered complete merely because it has been installed.

- [Architecture](docs/architecture.md)
- [Implementation status](docs/implementation-status.md)
- [Evidence and validation checklist](docs/evidence-checklist.md)
- [Detection engineering](docs/detection-engineering.md)

## Working principles

1. Preserve approved architecture decisions; do not introduce new platforms or services without an explicit design decision.
2. Validate every implementation step and retain evidence.
3. Record unresolved issues rather than hiding them.
4. Separate implemented capabilities from future improvements.
5. Use only authorized, controlled activity inside the lab environment.

## Repository structure

```text
.
├── README.md
└── docs/
    ├── architecture.md
    ├── implementation-status.md
    ├── evidence-checklist.md
    └── detection-engineering.md
```

## Disclaimer

This project is intended for defensive cybersecurity education and testing in systems and networks that you own or are explicitly authorized to assess.
