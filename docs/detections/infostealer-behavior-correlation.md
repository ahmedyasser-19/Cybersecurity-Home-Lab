# Detection Rule: Multi-Behavior Infostealer-Relevant Activity

> **Status:** Candidate / not yet validated  
> **Platform:** Splunk Enterprise + Sysmon Operational  
> **Scope:** Authorized lab telemetry only  
> **Purpose:** Correlate several suspicious discovery, persistence, and potential upload behaviors observed on the same endpoint. This is a triage rule, not proof of credential theft or successful exfiltration.

## 1. Detection logic

The rule looks for Sysmon process-creation events (Event ID 1) matching these behavior groups:

| Activity | Command-line indicator | ATT&CK mapping | Initial severity |
|---|---|---|---|
| File Discovery | Get-ChildItem / gci under C:\Users | T1083 — File and Directory Discovery | Medium |
| Credential Discovery | reg query containing password | T1552.002 — Unsecured Credentials: Credentials in Registry | High |
| Registry Persistence | reg add targeting CurrentVersion\Run | T1547.001 — Registry Run Keys / Startup Folder | High |
| Potential Upload | curl with POST or a local file reference | T1048.003 — provisional; validate protocol and C2 context | Critical |
| Network Discovery | ipconfig, arp, nbtstat, netsh interface, net config | T1016 — System Network Configuration Discovery | Low |

The correlation threshold below requires at least two distinct activity classes on the same host within a 15-minute bucket. This reduces single-command noise but does not establish process ancestry or prove a single attack chain.

## 2. SPL — candidate correlation detection

Before enabling this search, verify the index, host field, sourcetype, source, and EventCode against current Splunk data. The observed lab sourcetype is `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`; use the exact value returned by the current environment.

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| eval cmd=lower(coalesce(CommandLine,""))
| eval Activity=case(
    match(cmd,"get-childitem|\\bgci\\b") AND like(cmd,"%c:\\users%"),"File Discovery",
    like(cmd,"%reg query%") AND like(cmd,"%password%"),"Credential Discovery",
    like(cmd,"%reg add%") AND like(cmd,"%currentversion\\run%"),"Registry Persistence",
    like(cmd,"%curl%") AND match(cmd,"-x\\s*post|-d\\s*@"),"Potential Upload",
    match(cmd,"ipconfig|arp -a|nbtstat|netsh interface|net config"),"Network Discovery"
)
| where isnotnull(Activity)
| bin _time span=15m
| eventstats dc(Activity) AS distinct_activity_count
    count(eval(Activity="Credential Discovery" OR Activity="Registry Persistence" OR Activity="Potential Upload")) AS high_signal_count
    BY host _time
| where distinct_activity_count>=2
| eval MITRE_Tactic=case(
    Activity="File Discovery","Discovery",
    Activity="Credential Discovery","Credential Access",
    Activity="Registry Persistence","Persistence",
    Activity="Potential Upload","Exfiltration (provisional)",
    Activity="Network Discovery","Discovery"
)
| eval MITRE_Technique=case(
    Activity="File Discovery","T1083 - File and Directory Discovery",
    Activity="Credential Discovery","T1552.002 - Unsecured Credentials: Credentials in Registry",
    Activity="Registry Persistence","T1547.001 - Registry Run Keys / Startup Folder",
    Activity="Potential Upload","T1048.003 - Exfiltration Over Unencrypted/Obfuscated Non-C2 Protocol (provisional)",
    Activity="Network Discovery","T1016 - System Network Configuration Discovery"
)
| eval Severity=case(
    Activity="Potential Upload","Critical",
    Activity="Credential Discovery","High",
    Activity="Registry Persistence","High",
    Activity="File Discovery","Medium",
    true(),"Low"
)
| table _time host User Activity Severity MITRE_Tactic MITRE_Technique Image ParentImage ProcessGuid ParentProcessGuid CommandLine distinct_activity_count high_signal_count
| sort 0 _time
```

### Why this is a candidate, not a final alert

- It correlates by host and 15-minute bucket; it does not prove that events share a process tree.
- ProcessGuid and ParentProcessGuid should be reviewed to establish process ancestry.
- Command-line matching can miss obfuscated, renamed, encoded, or alternative tooling.
- Administrative scripts may produce similar discovery commands.
- Event ID 1 records process creation, not successful file access, registry modification, credential recovery, or data transfer.
- T1048.003 is provisional. Confirm the actual protocol and whether the traffic is C2 before finalizing the ATT&CK mapping.
- The rule depends on the active Sysmon configuration and the required fields being ingested.

## 3. Analyst response

For every match:

1. Expand the raw event and verify the command line, user, image, parent image, host, and timestamp.
2. Pivot on ProcessGuid and ParentProcessGuid; do not rely on timestamp proximity alone.
3. Review related Sysmon file, registry, and network events if those event types are enabled.
4. Compare activity with the approved Caldera operation report and the endpoint baseline.
5. Record benign explanations and missing telemetry.
6. Do not claim credentials were stolen or data was exfiltrated without independent evidence.

## 4. Validation plan

| Test | Expected result | Status |
|---|---|---|
| Authorized positive lab test produces at least two mapped behavior classes in one host/time bucket | Candidate search returns matching events | Pending |
| Benign administrative discovery activity | Analyst can identify/triage expected activity; tune if false positives are excessive | Pending |
| Process ancestry review | ProcessGuid relationships are checked and documented | Pending |
| Potential upload corroboration | Destination-side or network evidence reviewed where available | Pending |
| Field and sourcetype validation | Actual host, source, sourcetype, EventCode, and command-line fields confirmed | Pending |

Do not schedule this as a production alert until the positive and benign tests have been completed. Start with Trigger Once and a suitable time range; add throttling only after measuring normal frequency.

## 5. Evidence placeholders

Place sanitized screenshots directly after the relevant evidence section in the repository:

- Search results: `docs/evidence/screenshots/detections/DET-01-multibehavior-results.png`
- Expanded matching event: `docs/evidence/screenshots/detections/DET-02-expanded-event.png`
- Process ancestry pivot: `docs/evidence/screenshots/detections/DET-03-process-ancestry.png`
- Positive and benign validation: `docs/evidence/screenshots/detections/DET-04-validation.png`

These are placeholders only. Upload the corresponding screenshots before marking any validation item complete.
