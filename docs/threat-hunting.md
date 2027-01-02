# SOC Threat-Hunting Methodology

This document describes the reusable hunting workflow for the lab. Attack-specific hypotheses, SPL, timelines, and findings are maintained as independent case studies.

## 1. Validate the data before hunting

Begin with an inventory using a relevant time range:

```spl
index=*
| stats count by host source sourcetype
| sort - count
```

Then inspect the available Sysmon event IDs:

```spl
index=* source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by host EventCode
| sort host EventCode
```

Use the actual source and field names returned by the environment. If EventCode is not extracted, inspect the raw XML and adjust the search. Record the time window and missing event types.

## 2. Establish a baseline

- Identify expected endpoint processes, parent-child relationships, users, services, and network destinations.
- Separate routine administrative activity from unusual execution.
- Capture a baseline before running controlled test activity.
- Record host time zone and Splunk event-time behavior.

## 3. Develop a hypothesis

A hunt should state:
- The behavior being investigated.
- Why the behavior may be suspicious.
- Which telemetry should exist if the hypothesis is true.
- Which benign activities could produce similar events.
- What evidence would strengthen or weaken the hypothesis.

## 4. Investigate and pivot

Use the fields actually available in Sysmon and Windows Event Logs. Prefer ProcessGuid and parent ProcessGuid for Sysmon process relationships. Correlate file, registry, network, and process events with stable identifiers where possible. Document PID reuse, clock skew, ingestion delay, and missing event sources.

## 5. IOC analysis

For each indicator, record:
- Type and normalized value.
- Source event and timestamp.
- Host and user context.
- Why it is relevant.
- Confidence and known limitations.
- First seen / last seen.
- Search results across available indexes and sources.

An IOC match is a lead, not a final verdict. Preserve the event context and distinguish observed facts from analyst interpretation.

## 6. Validate and report

- Re-run the hunt over the exact test window.
- Compare positive test activity with benign examples.
- Record false positives and telemetry gaps.
- Save the SPL, event references, timeline, and investigation conclusion.
- Do not claim a behavior or outcome that is not directly supported by evidence.

## Case studies

- [Infostealer investigation](case-studies/infostealer/README.md)
