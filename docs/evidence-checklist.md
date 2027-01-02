# Evidence and Validation Checklist

Capture sanitized screenshots or text output for each milestone. Redact passwords, tokens, private keys, browser secrets, and personal data before committing evidence.

## Ubuntu / Splunk server

- [ ] Ubuntu release and current interface addresses.
- [ ] Splunk Enterprise version and package status.
- [ ] Splunk service running and Splunk Web reachable.
- [ ] Receiving port enabled and listener verified.
- [ ] Available indexes, hosts, sources, and sourcetypes recorded.
- [ ] Indexing health and available disk capacity verified.

## Windows target / Universal Forwarder

- [ ] Windows edition/build.
- [ ] VMware Tools installed; VMTools service Running; clipboard test completed.
- [ ] Universal Forwarder version and service status.
- [ ] Effective inputs.conf and outputs.conf reviewed with btool.
- [ ] Forwarder receiver shown active.
- [ ] Sysmon service and Sysmon Operational channel verified locally.
- [ ] Sysmon Operational, Security, System, and Application channels verified in effective inputs.
- [ ] Fresh events from the Windows host searchable in Splunk.
- [ ] Sysmon EventCode inventory and representative raw event captured.

## MITRE Caldera

- [ ] Caldera server version and service/listener state.
- [ ] Windows agent check-in verified in Caldera.
- [ ] Case-specific operation report saved with per-ability status and timestamps.
- [ ] Corresponding endpoint events located in Splunk.
- [ ] Any failed, skipped, or unobserved ability recorded accurately.

## Threat hunting and IOC correlation

- [ ] Telemetry inventory and time range captured before hunting.
- [ ] Baseline of normal endpoint and network activity.
- [ ] Search results for the case-study hypothesis.
- [ ] Representative process, file, registry, or network events captured where available.
- [ ] Correlation rationale and identifiers documented; do not use timestamp proximity alone.
- [ ] IOCs extracted and searched across available sources.
- [ ] False positives, confidence, and coverage gaps documented.
- [ ] Positive and benign tests captured before detection validation.

## Deferred network validation

- [ ] Tailscale authentication and tailnet membership.
- [ ] Peer connectivity and routing.
- [ ] Current forwarding path documented.

## Evidence handling

Do not commit credentials, tokens, private keys, browser databases, recovered secrets, or raw personal data. Prefer small sanitized screenshots and text outputs. Record date, test window, exact search, and result in the implementation status document.
