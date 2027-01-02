# Detection Engineering and SOC Investigation

## Purpose

This document defines the reusable detection-engineering workflow for the lab. Individual hypotheses and detection content belong in separate case studies.

## Investigation workflow

1. Validate data availability, host identity, index, source, sourcetype, time range, and event fields.
2. Establish a baseline for normal endpoint, user, application, and network activity.
3. Form a behavior-based hypothesis and state the telemetry required to test it.
4. Hunt across the available Sysmon and Windows Event Log sources.
5. Correlate events using the strongest identifiers actually present.
6. Extract and search IOCs across available sources.
7. Develop a focused detection only after reviewing positive and benign examples.
8. Record investigation outcome, confidence, scope, and telemetry limitations.

## Current telemetry sources

| Source | Typical investigative value | Limitation |
|---|---|---|
| Sysmon Operational | Process creation, network connections, file creation, registry changes, image loads, and other events selected by the active configuration | Coverage depends on Sysmon configuration; event IDs and fields must be verified |
| Windows Security | Authentication, account, audit, and policy events | Depends on audit policy and event channel permissions |
| Windows System | Service, driver, startup, and OS events | Not a substitute for process-level telemetry |
| Windows Application | Application-specific errors and operational context | Depends on application logging |

PowerShell Operational / Event ID 4104 is not part of the current collection baseline and must not be treated as a required source.

## Correlation principles

- Prefer Sysmon ProcessGuid and related process identifiers when present and correctly parsed.
- Use host identity and event time as supporting context, not as unique identifiers.
- When correlating Security events with Sysmon, account for different process-ID formats and possible PID reuse.
- Do not correlate events on timestamp proximity alone.
- Document missing fields, clock differences, delayed ingestion, and configuration gaps.

## IOC handling

Record each IOC with its source event, timestamp, host, user, context, confidence, and first/last-seen time. Search the indicator across all available indexes and sources. Distinguish an IOC match from proof of malicious activity. Never store recovered passwords, browser credential contents, or other secrets in the repository.

## Detection record

For each proposed detection, document:
- Name and objective.
- Behavior hypothesis and ATT&CK mapping where appropriate.
- Required index, sourcetype, event IDs, and fields.
- SPL search and assumptions.
- Positive test and expected match.
- Benign/negative test and expected non-match.
- False positives and tuning.
- Investigation pivots.
- Telemetry gaps and known bypasses.
- Validation date and evidence reference.

A saved search is not a scheduled alert. No detection is validated until it is tested against the intended telemetry and its limitations are recorded.
