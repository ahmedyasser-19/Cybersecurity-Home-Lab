# Evidence and Validation Checklist

Capture sanitized screenshots or text output for each milestone. Redact passwords, tokens, private keys, browser secrets, and personal data before committing evidence.

## Ubuntu / Splunk server

- [ ] Ubuntu release and current interface addresses.
- [ ] Splunk Enterprise version and package status.
- [ ] Splunk service running and Splunk Web reachable.
- [ ] Receiving port enabled and listener verified.
- [ ] Available indexes, hosts, sources, and sourcetypes recorded.

## Windows target / Universal Forwarder

- [ ] Windows edition and build.
- [ ] Universal Forwarder version and service status.
- [ ] Effective inputs.conf and outputs.conf reviewed.
- [ ] Security channel exists and is readable by the forwarder.
- [ ] Audit Process Creation (4688) policy checked.
- [ ] Include command line in process creation events setting checked.
- [ ] Object Access auditing and test-file SACL checked if 4663 is required.
- [ ] Filtering Platform Connection auditing checked only if 5156 is required.
- [ ] PowerShell Script Block Logging checked only if 4104 is required.

## Infostealer scenario evidence

- [ ] Caldera operation report saved with per-ability status and timestamps.
- [ ] Confirmed process execution evidence (Security 4688, if configured).
- [ ] Browser credential-store path references recorded without exposing credential contents.
- [ ] File/object access evidence (Security 4663) if configured.
- [ ] Staging/copy evidence, if observable in the configured native logs.
- [ ] Network connection evidence (Security 5156) if configured.
- [ ] Destination and protocol context recorded.
- [ ] No credential theft or successful transfer claim without outcome evidence.

## Hunting and IOC correlation

- [ ] Telemetry inventory and time range captured before hunting.
- [ ] Baseline of normal browser and administrative activity.
- [ ] Search results for process creation and credential-store references.
- [ ] Search results for file/object access, if available.
- [ ] Search results for network context, if available.
- [ ] Correlation rationale and identifiers documented; do not use timestamp proximity alone.
- [ ] IOCs extracted and searched across the available sources.
- [ ] False positives and coverage gaps documented.
- [ ] Positive test and benign/negative test captured before detection validation.

## Deferred network validation

- [ ] Tailscale authentication and tailnet membership.
- [ ] Peer connectivity and routing.
- [ ] Current forwarding path documented.

## Evidence handling

Do not commit credentials, tokens, private keys, browser databases, recovered secrets, or raw personal data. Prefer small sanitized screenshots and text outputs. Record date, test window, exact search, and result in the implementation status document.
