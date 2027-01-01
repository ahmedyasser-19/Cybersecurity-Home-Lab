# Threat Hunting – Infostealer

## Objective and scope

This runbook covers one scenario only: controlled infostealer-style activity that attempts to locate and access stored browser credentials on the Windows Server lab target. Ransomware and brute-force scenarios are excluded.

The objective is to establish what the endpoint recorded, correlate the available evidence, and determine whether the behavior is suspicious. Do not claim that credentials were stolen, decrypted, or successfully transferred unless separate evidence proves that outcome.

**Telemetry design:** Sysmon is not used in this project. The searches below are based on Windows-native event sources and are conditional on their audit policies, SACLs, collection, and field extraction being configured.

## Attack behavior under investigation

Use the Caldera operation report as the source of truth for which abilities actually ran. The intended behavior pattern is:

1. **Execute** – an unfamiliar process starts on the Windows target.
2. **Locate** – the process looks for browser profile or credential-store paths.
3. **Copy / stage** – a credential database file may be copied to a staging location.
4. **Connect** – the process or a related child process communicates with the Caldera host or another destination.

This is a hypothesis chain, not proof that every stage succeeded. A server may not contain the expected browser profile. Match each stage to the operation report and event evidence.

Candidate ATT&CK mapping: **T1555 – Credentials from Password Stores**; **T1555.003 – Credentials from Web Browsers** only if the actual target is a browser credential store. If the target is Windows Credential Manager, reassess the sub-technique.

## Stage 00 – Telemetry discovery

Start with the actual event inventory. Set the time picker to the known Caldera operation window, then widen it if needed.

```spl
index=*
| stats count by host source sourcetype
| sort - count
```

Then inspect Security event IDs:

```spl
index=* sourcetype="WinEventLog:Security"
| stats count by host EventCode
| sort - count
```

Use the actual sourcetype returned by the environment. If Security events are stored under a different sourcetype or index, substitute the observed values. Record missing event IDs as telemetry gaps.

## Stage 01 – Process creation and baseline

Security Event ID 4688 can provide process creation evidence when Process Creation auditing is enabled. Command-line content additionally requires the policy that includes command lines in process creation events.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4688
| table _time host SubjectUserName NewProcessName ProcessCommandLine CreatorProcessName ProcessId
| sort 0 _time
```

Field names vary with XML rendering and field extraction. Inspect raw events and replace field names with those actually present. Build a baseline of common processes, users, paths, and parent processes before classifying anything as suspicious.

## Stage 02 – Browser credential-store references

Search process-creation command lines for common browser credential-store names. This is a lead, not proof of file access.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4688
| eval cmd=coalesce(ProcessCommandLine, CommandLine, "")
| where match(cmd, "(?i)login data|logins\\.json|key4\\.db")
| table _time host SubjectUserName NewProcessName CreatorProcessName ProcessId cmd
| sort 0 _time
```

Review the full event, executable path, signer/hash where available from an approved source, user, and parent process. A legitimate browser, backup utility, profile migration tool, or password-manager import may explain a match.

## Stage 03 – File/object access

Security Event ID 4663 can show audited access to an object only when Object Access auditing and an appropriate SACL are configured on the target file or directory.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4663
| eval obj=coalesce(ObjectName, Object_Name, "")
| where match(obj, "(?i)login data|logins\\.json|key4\\.db")
| table _time host SubjectUserName ProcessName ObjectName AccessMask
| sort 0 _time
```

Do not assume that 4663 is a complete file-read record. Confirm the access type and SACL coverage. If no results appear, first verify policy, SACL, channel collection, and the test window.

## Stage 04 – Network context

Security Event ID 5156 may provide permitted Windows Filtering Platform connection context when the relevant auditing is enabled. This source can be high volume.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=5156
| table _time host Application ProcessID Direction SourceAddress SourcePort DestAddress DestPort Protocol
| sort 0 _time
```

Check whether the destination is the known Caldera host and expected agent channel, or another destination. The Caldera channel itself is expected lab traffic and must not be discarded before review. A connection does not prove that credential material was sent.

## Stage 05 – Cross-event correlation

Correlate process creation, credential-store references, object access, and network events using the strongest identifiers actually present.

- Prefer process identifiers plus host and narrow time windows when no stable GUID is available.
- Check parent/child process context where the events expose it.
- Windows Security PID values may be represented differently across events; normalize before joining.
- PID reuse and delayed event arrival can create false links. Document these limitations.
- Do not join events based on time proximity alone.

A practical investigation timeline should include: event time, host, user, process image, command line, parent context, object path, access type, destination, and source event ID.

## Stage 06 – IOC extraction and pivoting

Potential artifacts include:
- Unusual executable path, filename, hash, signer, or parent process.
- Browser credential-store path references.
- Unexpected staging path or copied database filename.
- Destination IP, hostname, port, and protocol.
- User and host involved.

For each IOC, record where it was observed, first/last seen, related process and user, confidence, and benign explanations. Search each IOC across the available indexes and time range. Do not commit browser databases, passwords, tokens, or recovered secrets.

## Investigation verdict

Use one of these evidence-based outcomes:

- **Confirmed behavior observed** – the event proves the specific action, such as process creation or audited object access.
- **Suspicious chain supported** – multiple independent events are linked with defensible identifiers and timing.
- **Attempt observed; outcome unconfirmed** – a command or operation was launched, but the intended result is not proven.
- **Not observed / telemetry unavailable** – no match was found, or required telemetry was not collected.
- **Benign explanation identified** – activity is explained by expected browser, backup, migration, or administrative behavior.

A command line naming a credential store does not prove a read. A file-access event does not prove decryption or credential recovery. A network event does not prove exfiltration.

## From hunt to detection

Only promote a hunt to a detection after:
1. The required event source and fields are confirmed in Splunk.
2. The positive infostealer lab test produces the expected evidence.
3. Benign browser, backup, migration, and administrative activity is tested.
4. False positives and missing telemetry are documented.
5. The query is tuned and retested.

A saved SPL search is not a scheduled alert. Record scheduling separately if it is later approved and configured.

## Evidence to retain

- Telemetry inventory and time range.
- Caldera operation report with per-ability status.
- Expanded process-creation event(s).
- Credential-store reference and any audited object-access events.
- Network context, if collected.
- Correlated timeline and IOC list.
- Positive and benign test results.
- Final verdict, confidence, and telemetry limitations.
