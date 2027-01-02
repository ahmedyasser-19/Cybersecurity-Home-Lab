# SOC Threat-Hunting Methodology

## Objective

Start with the telemetry that is actually available, understand normal process activity, inspect command lines, hunt for suspicious behaviors, correlate evidence, and only then develop focused detection rules. This is the reusable SOC workflow; the Infostealer investigation remains a separate case study.

## Lab context and analyst standard

- Primary Windows endpoint: use the hostname returned by the current Splunk data, not a historical example.
- Primary process source: `WinEventLog:Microsoft-Windows-Sysmon/Operational`.
- The observed Splunk sourcetype in the lab is `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`; verify it before running searches.
- The searches below assume Sysmon Event ID 1 is indexed and fields such as `CommandLine`, `Image`, `ParentImage`, `ProcessGuid`, and `ParentProcessGuid` are extracted.

**Analyst rule:** a process command can prove an attempt or execution, but it does not automatically prove the intended outcome. A curl command is not proof that a remote server received a file; a registry command line is not proof that a value was successfully written; a search command is not proof that files or credentials were recovered.

## Hunting workflow

| Stage | Question | Expected output |
|---|---|---|
| 00 — Telemetry | What data do I have? | Hosts, sources, sourcetypes, event volume |
| 01 — Baseline | What normally runs? | Common processes, users, parent processes |
| 02 — Process review | What commands ran? | Time-ordered process execution evidence |
| 03 — Behavior hunts | Are suspicious actions present? | Behavior findings mapped to ATT&CK where justified |
| 04 — Correlation | Are events related? | Evidence-based timeline and process ancestry |
| 05 — Detection | Can I reliably detect it again? | Tested alert with tuning and documented limits |

Set the time picker to cover the authorized Caldera activity. Start with a narrow known activity window, then widen it only if required. Use the Events tab when collecting evidence; Statistics is useful for summaries but can hide individual event context.

**Evidence placeholder — workflow overview:**  
`docs/evidence/screenshots/threat-hunting/TH-00-workflow-overview.png`  
_Status: capture and upload the screenshot; placeholder only._

## Common fields

| Field | Use |
|---|---|
| `_time`, `host`, `User` | When, where, and under which account an event occurred |
| `Image`, `ParentImage` | Executable path and parent executable |
| `CommandLine` | Command and arguments used to launch the process |
| `ProcessGuid`, `ParentProcessGuid` | Correlate a process instance with its parent and related Sysmon events |
| `EventCode` | Sysmon event identifier, if extracted |

**Evidence placeholder — expanded event fields:**  
`docs/evidence/screenshots/threat-hunting/TH-01-expanded-sysmon-event.png`  
_Status: capture and upload the screenshot; placeholder only._

## Before running searches

1. Confirm the correct index, host, source, sourcetype, and time range.
2. Confirm the event fields exist in the current data.
3. Use the exact source/sourcetype values returned by the environment.
4. Inspect raw XML if a field is not extracted.
5. Record the search and time range with every evidence capture.

## HUNT 00 — Telemetry discovery

**Purpose:** identify which endpoints and Windows event sources are available before making assumptions.  
**ATT&CK:** discovery context only; no technique assigned.

```spl
index=*
| stats count by host source sourcetype
| sort - count
```

Confirm the endpoint name and whether Sysmon, Security, System, and Application sources are present. Use the exact values returned in later searches.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-02-telemetry-inventory.png`  
_Capture the full results table with host, source, sourcetype, and count._

## HUNT 01 — Process activity baseline

**Purpose:** understand common executables, parent processes, and users.  
**ATT&CK:** baseline activity; no malicious technique assigned.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| stats count by Image ParentImage User
| sort - count
```

High-volume Splunk forwarder processes may be normal. Compare unusual paths and parent-child combinations; do not label a process malicious only because it is uncommon.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-03-process-baseline.png`  
_Capture the Statistics table showing Image, ParentImage, User, and count._

## HUNT 02 — Process and command-line review

**Purpose:** review process creation events in time order and identify commands worth investigating.  
**ATT&CK:** supports multiple techniques; do not assign one technique to this broad review.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

Use this stage to identify candidate behavior. ProcessGuid identifies a process instance; ParentProcessGuid helps connect it to the process that launched it.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-04-process-commandline-review.png`  
_Capture the Events tab with the full command line and at least one expanded event._

## HUNT 03 — File and directory discovery

**Purpose:** find commands that enumerate files or directories under user profiles.  
**ATT&CK:** T1083 — File and Directory Discovery.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where match(cmd,"get-childitem|\\bgci\\b")
| where like(cmd,"%c:\\users%")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

A matching process event proves the search command was launched; it does not prove files were copied or collected.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-05-file-discovery.png`  
_Capture the matching PowerShell process event expanded with full CommandLine and process ancestry._

## HUNT 04 — Credential discovery

**Purpose:** find registry queries that search for password-related data.  
**ATT&CK:** T1552.002 — Unsecured Credentials: Credentials in Registry.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where like(cmd,"%reg query%") AND like(cmd,"%password%")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

Treat this as a credential-discovery indicator. Do not claim credentials were obtained unless output or other evidence shows credential material was actually recovered.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-06-credential-discovery.png`  
_Capture the matching reg query event, full target path, and parent process._

## HUNT 05 — Network discovery

**Purpose:** find commands used to inspect local network configuration and neighboring systems.  
**ATT&CK:** T1016 — System Network Configuration Discovery; use more specific sub-techniques only when the behavior supports them.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where match(cmd,"ipconfig|arp -a|nbtstat|netsh interface|net config")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

These commands can also be used by administrators and troubleshooting tools. Review user, parent process, timing, and surrounding activity.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-07-network-discovery.png`  
_Capture events showing the network commands; expand combined cmd.exe commands._

## HUNT 06 — Registry Run-key persistence

**Purpose:** find commands that attempt to create an autorun value in the current-user Run key.  
**ATT&CK:** T1547.001 — Registry Run Keys / Startup Folder.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where like(cmd,"%reg add%") AND like(cmd,"%currentversion\\run%")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

Event ID 1 proves command execution, not successful registry modification. Use Sysmon registry Event ID 12 or 13, if enabled, or inspect the relevant key to confirm the change.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-08-registry-runkey.png`  
_Capture the REG ADD command and registry confirmation if available._

## HUNT 07 — Data collection and staging review

**Purpose:** look for commands that may copy, move, or archive files before transfer.  
**ATT&CK:** T1005 — Data from Local System (candidate mapping; requires supporting evidence).

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where match(cmd,"copy-item|robocopy|xcopy|compress-archive|7z|makecab")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

This is a follow-up hunt for possible staging activity. If there are no results, record the empty result. Absence of results does not prove that collection did not occur; other tools or uncollected telemetry may be involved.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-09-collection-staging.png`  
_Capture the matching command and source/destination paths, or the empty result._

## HUNT 08 — Potential data exfiltration

**Purpose:** find curl commands that attempt to send local file content using HTTP POST.  
**ATT&CK:** T1048.003 — Exfiltration Over Unencrypted/Obfuscated Non-C2 Protocol (provisional; confirm protocol and whether traffic is C2 before final mapping).

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| where like(cmd,"%curl%")
| where match(cmd,"-x\\s*post|-d\\s*@")
| table _time host User Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

A matching command is a potential upload attempt. Do not report successful exfiltration without evidence that the destination received the data. Corroborate with destination-side logs or network telemetry when available.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-10-potential-exfiltration.png`  
_Capture the curl event with URL, local file reference, parent process, and destination-side evidence if available._

## HUNT 09 — Correlation and attack timeline

**Purpose:** bring candidate behaviors into one time-ordered view. This is an investigation aid, not proof that every event belongs to one attack chain.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| eval Activity=case(
    like(cmd,"%get-childitem%") AND like(cmd,"%c:\\users%"),"File Discovery",
    like(cmd,"%reg query%") AND like(cmd,"%password%"),"Credential Discovery",
    like(cmd,"%ipconfig%") OR like(cmd,"%arp -a%") OR like(cmd,"%nbtstat%") OR like(cmd,"%netsh interface%") OR like(cmd,"%net config%"),"Network Discovery",
    like(cmd,"%reg add%") AND like(cmd,"%currentversion\\run%"),"Registry Persistence",
    like(cmd,"%curl%") AND (like(cmd,"%post%") OR like(cmd,"% -d @%")),"Potential Upload"
)
| where isnotnull(Activity)
| eval MITRE=case(
    Activity="File Discovery","T1083",
    Activity="Credential Discovery","T1552.002",
    Activity="Network Discovery","T1016",
    Activity="Registry Persistence","T1547.001",
    Activity="Potential Upload","T1048.003 (provisional)"
)
| table _time host User Activity MITRE Image ParentImage CommandLine ProcessGuid ParentProcessGuid
| sort 0 _time
```

Correlation checks: same host, compatible timestamps, same user where expected, and process GUID relationships. Do not correlate events based on time proximity alone.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-11-correlated-timeline.png`  
_Capture the Events view, expanded relevant events, ProcessGuid, and ParentProcessGuid._

## From hunting to detection

Only convert a hunt into an alert after reviewing matching events and tuning expected administrative activity.

1. Choose one behavior-specific query; avoid turning a broad timeline into a noisy alert.
2. Validate matching events and confirm required fields are populated correctly.
3. Set an appropriate time window and trigger when results exceed the chosen threshold.
4. Start with Trigger Once. Add throttling only after understanding expected event frequency.
5. Give the alert a clear name, description, severity, and justified ATT&CK mapping.
6. Test with authorized lab activity and a benign comparison; document false positives and detection gaps.

The companion [Infostealer behavior correlation detection](detections/infostealer-behavior-correlation.md) is a candidate rule and must pass positive/benign validation before being described as validated.

**Evidence placeholder:**  
`docs/evidence/screenshots/threat-hunting/TH-12-detection-validation.png`  
_Capture the saved search/alert configuration and positive plus benign test results._

## Evidence index

| Hunt | Screenshot filename |
|---|---|
| Workflow overview | `TH-00-workflow-overview.png` |
| Expanded event fields | `TH-01-expanded-sysmon-event.png` |
| 00 — Telemetry inventory | `TH-02-telemetry-inventory.png` |
| 01 — Process baseline | `TH-03-process-baseline.png` |
| 02 — Process review | `TH-04-process-commandline-review.png` |
| 03 — File discovery | `TH-05-file-discovery.png` |
| 04 — Credential discovery | `TH-06-credential-discovery.png` |
| 05 — Network discovery | `TH-07-network-discovery.png` |
| 06 — Run-key persistence | `TH-08-registry-runkey.png` |
| 07 — Collection/staging | `TH-09-collection-staging.png` |
| 08 — Potential exfiltration | `TH-10-potential-exfiltration.png` |
| 09 — Correlated timeline | `TH-11-correlated-timeline.png` |
| Detection validation | `TH-12-detection-validation.png` |

Place each screenshot immediately after the corresponding documentation section in the GitHub-rendered workflow by using the matching path above. Until uploaded, each reference is an explicit placeholder, not evidence of completion.

## Current status

Methodology and SPL examples are documented. Findings, successful outcomes, and production-ready detections remain unconfirmed until searches are run against the current lab data and evidence is reviewed.
