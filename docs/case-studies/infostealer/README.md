# Case Study: Infostealer-Style Browser Credential Store Access

> **Classification:** Controlled defensive lab investigation  
> **Target:** Windows Server 2019 lab endpoint  
> **Telemetry platform:** Sysmon + Windows Event Logs → Splunk Enterprise  
> **Emulation platform:** MITRE Caldera  
> **Scope:** One case study only. This document does not define the scope of the overall SOC platform.

## 1. Executive summary

This case study examines whether endpoint telemetry can identify suspicious process activity associated with browser credential-store discovery or access. The investigation correlates process execution, file activity, registry activity where relevant, and network context.

The objective is to assess observable behavior and telemetry coverage. A process command line, a file path reference, a file event, or a network connection alone does **not** prove that credentials were read, decrypted, collected, or exfiltrated.

## 2. Investigation questions

1. Which process or process tree performed the activity?
2. Did the process reference or access browser profile / credential-store locations?
3. Is there corroborating file or registry activity?
4. Did the process establish network connections during the investigation window?
5. Do the events align with the Caldera operation report?
6. What can be concluded from the available evidence, and what remains unproven?

## 3. Evidence prerequisites

Before hunting, record:

- Windows hostname and the exact test time window (including time zone).
- Caldera operation ID/name and per-ability status.
- Sysmon configuration version/hash and enabled event types.
- Splunk index, host, source, sourcetype, and event timestamp behavior.
- Benign baseline activity for the same endpoint.

Sysmon is installed and Sysmon Operational events have been observed in Splunk. Confirm that the specific event IDs required below are enabled by the active Sysmon configuration. Do not assume that every Sysmon event type is collected.

## 4. Stage 1 — Establish the telemetry baseline

Inventory sources:

```spl
index=* host="<WINDOWS_HOST>" earliest=-24h
| stats count by host source sourcetype
| sort - count
```

Inventory Sysmon Event IDs:

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-24h
| stats count by EventCode
| sort EventCode
```

If the source or EventCode field differs, inspect a raw event and use the actual field values. Record missing event types as coverage gaps.

## 5. Stage 2 — Process execution

Sysmon Event ID 1 records process creation when enabled.

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| table _time host User Image CommandLine ProcessGuid ParentImage ParentCommandLine ParentProcessGuid
| sort 0 _time
```

Review process image, signer/hash if available, command line, parent process, user, and ProcessGuid. Establish whether the process is expected for the endpoint and test window.

## 6. Stage 3 — Browser credential-store references

Search process command lines for common browser credential-store names. This is a lead only; it does not prove file access.

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=coalesce(CommandLine, "")
| where match(cmd, "(?i)Login Data|logins\\.json|key4\\.db")
| table _time host User Image CommandLine ProcessGuid ParentImage ParentProcessGuid
| sort 0 _time
```

Validate that the path is relevant to an actual browser profile on the target. Record benign explanations such as browser maintenance, backup, migration, endpoint protection, or password-manager activity.

## 7. Stage 4 — File activity

Sysmon Event ID 11 can record file creation. Events 23 or 26 may record file deletion depending on the active configuration. These are not universal file-read audit events.

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" (EventCode=11 OR EventCode=23 OR EventCode=26)
| eval target=coalesce(TargetFilename, "")
| where match(target, "(?i)Login Data|logins\\.json|key4\\.db")
| table _time EventCode Image ProcessGuid TargetFilename User
| sort 0 _time
```

A missing result may mean the relevant event type is not enabled or the behavior did not generate that event. Do not interpret Event ID 11 as proof of file reading.

## 8. Stage 5 — Network context

Sysmon Event ID 3 records network connections only when network connection monitoring is enabled in the active Sysmon configuration.

```spl
index=* host="<WINDOWS_HOST>" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| table _time Image ProcessGuid User Protocol Initiated SourceIp SourcePort DestinationIp DestinationPort
| sort 0 _time
```

Compare destination and process context with the authorized Caldera infrastructure and known baseline. A network connection does not prove that browser credentials or other sensitive content were transmitted.

## 9. Stage 6 — Correlation

Correlate process, file, registry, and network events using Sysmon ProcessGuid where it is present and reliably parsed.

- Prefer ProcessGuid / ParentProcessGuid over PID-only joins.
- Preserve hostname and time-window context.
- Confirm that event timestamps align with the Caldera operation.
- Do not correlate events using timestamp proximity alone.
- Document missing events, delayed ingestion, clock differences, and alternative explanations.

A useful investigation timeline contains: timestamp, host, user, process image, command line, parent process, ProcessGuid, target path, event ID, destination, and source event reference.

## 10. Stage 7 — IOC analysis

For every candidate IOC, record:

| Field | Required value |
|---|---|
| Indicator | Normalized IP, domain, hash, path, or process value |
| Source | Event source, sourcetype, Event ID, and event reference |
| Context | Host, user, process, parent process, and test window |
| Confidence | Low / medium / high with rationale |
| First / last seen | Observed time bounds |
| Disposition | Benign, suspicious, malicious, or undetermined |

Search candidate indicators across all available indexes and sources. An IOC match is a lead and must be interpreted in context. Never commit passwords, browser databases, recovered secrets, or credential material to the repository.

## 11. Findings and conclusion template

Complete this section only after reviewing actual event evidence.

- **Observed behavior:** [Evidence-backed summary]
- **Affected host/user:** [Observed values]
- **Process chain:** [Image, parent, ProcessGuid]
- **File/registry evidence:** [Events and limitations]
- **Network evidence:** [Events and limitations]
- **IOC findings:** [Indicators and confidence]
- **Caldera alignment:** [Per-ability result and event references]
- **Benign explanations considered:** [List]
- **Conclusion:** [Supported conclusion only]
- **Confidence:** [Low / medium / high]
- **Telemetry gaps:** [Missing event types/fields]
- **Recommended detection:** [Only if supported by positive and benign tests]

Do not fill findings with assumptions or expected outcomes.

## 12. Detection validation criteria

A detection based on this case study is not validated until:

1. A controlled positive test produces the expected telemetry and detection match.
2. A benign test does not produce an unjustified high-confidence alert.
3. Required Sysmon event IDs and fields are verified in Splunk.
4. False positives, tuning, and telemetry limitations are documented.
5. The SPL, time range, event references, and validation date are retained.

## 13. ATT&CK context

Potential mapping: **T1555 — Credentials from Password Stores**. Use **T1555.003 — Credentials from Web Browsers** only when the observed target is specifically a browser credential store. Do not assign a sub-technique based only on a generic process name or an unverified path.

## 14. Evidence references

Store sanitized screenshots under `docs/evidence/screenshots/telemetry/` and reference their exact filenames in the investigation record. Keep raw event exports and sensitive endpoint artifacts out of the public repository.
