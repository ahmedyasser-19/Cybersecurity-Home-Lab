# Evidence and Validation Checklist

Capture screenshots or text output that proves each milestone. Redact passwords, tokens, private keys, and other secrets before committing evidence.

## Ubuntu / Splunk server

- [ ] Ubuntu release and kernel version.
- [ ] Current interface addresses and routing table.
- [ ] Splunk package version and package installation status.
- [ ] Splunk first-run acceptance completed.
- [ ] Splunk service running.
- [ ] Splunk Web reachable.
- [ ] Receiving port configuration documented.
- [ ] Receiving listener verified locally.

Suggested commands (run on Ubuntu):

```bash
lsb_release -a
ip -br addr
ip route
dpkg -s splunk | grep -E '^(Status|Version|Architecture):'
sudo /opt/splunk/bin/splunk status
sudo ss -lntp
```

## Windows target / forwarder

- [ ] Windows edition and build.
- [ ] Sysmon service and driver status.
- [ ] Sysmon configuration source and version documented.
- [ ] Universal Forwarder version.
- [ ] Universal Forwarder service status.
- [ ] Effective inputs configuration reviewed.
- [ ] Effective outputs configuration reviewed.
- [ ] Required event channels confirmed to exist.
- [ ] Forwarder-to-Splunk connectivity tested.

Suggested PowerShell checks (run on Windows):

```powershell
Get-Service *Splunk*
Get-Service Sysmon*
Test-NetConnection -ComputerName <SPLUNK_SERVER_IP> -Port <RECEIVING_PORT>
```

Replace placeholders only after confirming the actual Splunk server address and configured receiving port.

## Splunk ingestion

- [ ] A baseline Windows event is searchable.
- [ ] A Sysmon event is searchable.
- [ ] Source, sourcetype, host, index, and timestamp are correct.
- [ ] Events arrive after a controlled test action.
- [ ] At least two relevant telemetry sources can be correlated.

## Network / Tailscale (deferred)

- [ ] Tailscale authenticated on each intended node.
- [ ] Nodes appear in the same tailnet.
- [ ] Peer addresses recorded.
- [ ] Required peer-to-peer connectivity tested.
- [ ] Routing and firewall behavior documented.

## Evidence handling

Do not commit:
- Credentials, API keys, access tokens, private keys, recovery codes.
- Unredacted personal data or unrelated production logs.
- Large raw log bundles unless explicitly needed and reviewed.

Prefer small, sanitized screenshots and text outputs. Record the date and the exact validation step in the implementation status document.
