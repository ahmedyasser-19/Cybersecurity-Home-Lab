# Detection Engineering and SOC Investigation

## Scope

The current detection use case is limited to **infostealer-style access to stored browser credentials**. Ransomware and brute-force detections are not part of the current scope.

Sysmon is excluded from the approved design. Searches must use verified Windows-native telemetry and must state their source and field assumptions.

## Investigation workflow

1. Validate data availability, host identity, index, source, sourcetype, time range, and event fields.
2. Establish a baseline for normal browser, backup, migration, and administrative activity.
3. Hunt for suspicious process creation and references to browser credential-store files.
4. Review file/object access and staging evidence where Security auditing provides it.
5. Correlate network activity with the process and file context where reliable identifiers are available.
6. Extract and search IOCs across available events.
7. Develop a focused detection only after reviewing positive and benign examples.
8. Record the investigation outcome and confidence, including missing telemetry.

## Candidate Windows telemetry

| Event | Purpose | Dependency / limitation |
|---|---|---|
| Security 4688 | Process creation and possible command line | Process Creation auditing; command-line inclusion must be enabled |
| Security 4663 | Object access to a file | Object Access auditing and a suitable SACL; not a universal file-read log |
| Security 5156 | Permitted network connection | Filtering Platform Connection auditing; may be high volume |
| PowerShell 4104 | PowerShell script-block content | Script Block Logging policy and channel collection |

These event IDs are candidates only. Confirm that they exist in the live Splunk data before using them in a hunt. Sysmon fields such as ProcessGuid are not assumed.

## Infostealer behavior hypothesis

A non-browser process that references or accesses a browser credential store, stages a copy, and then communicates externally deserves investigation. Each signal alone is insufficient:

- A path or filename reference is not proof that the file was read.
- A file-access event is not proof that credentials were decrypted or recovered.
- A network connection is not proof that credential data was transmitted.
- Caldera operation completion is not proof that every ability succeeded.

Candidate ATT&CK mapping: T1555 Credentials from Password Stores; T1555.003 Web Browsers only when the observed target is a browser store. Reassess if the target is another password store.

## Correlation principles

- Prefer reliable process identifiers and parent/child context when the event sources expose them.
- Windows Security events may not provide a stable cross-event process GUID. If correlation relies on PID and time, document PID reuse and time-window limitations.
- Do not correlate events on time proximity alone.
- Treat hostname, username, path, process name, and IP address as context rather than unique identifiers.
- Keep the Caldera host and its agent communications in scope; do not filter out expected lab traffic before reviewing it.

## IOC handling

Record each IOC with its source event, timestamp, host, user, context, confidence, and first/last-seen time. Search the IOC across all available indexes and sources, but distinguish an IOC match from proof of malicious activity. Never store recovered passwords or browser credential contents in the repository.

## Detection record

For each proposed detection, document:
- Name and objective.
- Behavior and ATT&CK mapping.
- Required index, sourcetype, event IDs, and fields.
- SPL search and assumptions.
- Positive test and expected match.
- Benign/negative test and expected non-match.
- False positives and tuning.
- Investigation pivots.
- Telemetry gaps and known bypasses.
- Validation date and evidence reference.

No detection is validated until it is tested against the intended telemetry and its limitations are recorded. A saved search is not a scheduled alert.
