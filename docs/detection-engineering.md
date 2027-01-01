# Detection Engineering and SOC Investigation

## Objective

Build repeatable detections from validated telemetry rather than relying on isolated indicators or assumptions.

## Workflow

1. **Validate data availability** — confirm the required Windows Event Log or Sysmon source is arriving.
2. **Establish a baseline** — understand normal event volume, hosts, users, processes, and network behavior.
3. **Generate controlled activity** — perform only authorized lab actions and record the test window.
4. **Identify observable events** — locate process, network, authentication, and system activity where the relevant sources are configured.
5. **Correlate evidence** — connect events using host, user, process identifiers, timestamps, parent-child relationships, and network endpoints as appropriate.
6. **Develop a detection** — write a focused SPL search with explicit data-source assumptions.
7. **Validate the detection** — test both expected matches and benign cases; document gaps.
8. **Record investigation findings** — summarize timeline, affected host, relevant entities, evidence, confidence, and limitations.

## Telemetry considerations

Potential sources include:
- Windows Security event logs, if the relevant audit policy and channel are enabled.
- Sysmon Operational events, if Sysmon is installed, configured, and its channel is collected.
- PowerShell Operational logs, if enabled and collected.
- Network telemetry, if a configured source provides it.

The presence of an installed agent does not prove that a source is enabled or ingested.

## Correlation principles

- Normalize timestamps and account for clock differences.
- Use stable identifiers where available; process IDs alone can be reused.
- Treat hostname, username, IP address, and process name as context, not unique identifiers.
- Distinguish an IOC match from proof of malicious activity.
- Preserve raw event evidence and document missing fields.

## Detection record template

For each detection, document:
- Detection name and objective.
- Threat behavior being investigated.
- Required index, sourcetype, and fields.
- SPL search.
- Expected positive test result.
- Benign / negative test result.
- False-positive considerations.
- Investigation pivots.
- Known telemetry gaps.
- Validation date and evidence reference.

No detection should be described as validated until it has been tested against the intended telemetry.
