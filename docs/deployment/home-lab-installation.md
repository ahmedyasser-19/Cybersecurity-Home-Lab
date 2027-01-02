# Home Lab Installation and Deployment Runbook

> Evidence-driven record of the lab build. This guide distinguishes commands and settings supported by recorded evidence from items that still need screenshots or live verification. Do not copy historical IP addresses without checking the current VM network.

## 1. Scope and approved architecture

The lab has three virtual machines:

| VM | Role | Components |
|---|---|---|
| Kali Linux | Adversary-emulation/operator host | MITRE Caldera |
| Windows Server | Single monitored target | Splunk Universal Forwarder; Windows-native event logs |
| Ubuntu 24.04 LTS | SIEM | Splunk Enterprise 10.9.0.3, native .deb installation |

Tailscale is the intended overlay network and is installed on Kali Linux, Windows Server, and Ubuntu. The VMs do **not** need to share one fixed private subnet for peer-to-peer lab communication when Tailscale is authenticated and routing/firewall policy permits it. VMware NAT/Host-only networking may still be used for internet access or local VM management. Tailscale login, tailnet membership, and peer-to-peer tests were previously deferred and remain unverified until evidence is collected.

**SOC scope:** platform operations, endpoint telemetry, threat hunting, IOC analysis, detection engineering, and incident investigation. Individual attack scenarios are maintained as separate case studies.

**Telemetry decision:** Sysmon is part of the approved Windows telemetry baseline. Collect Sysmon Operational plus the Windows Security, System, and Application channels. PowerShell Operational is not part of the current baseline.

## 2. Important network history — verify before use

The supplied deployment documents refer to an earlier VMnet1 network (historical only; not a mandatory topology):
- Subnet: `192.168.10.0/24`
- Windows target: `192.168.10.128`
- Ubuntu SIEM: `192.168.10.130`
- Windows → Ubuntu forwarding: TCP 9997
- Windows → Kali Caldera: TCP 8888
- Splunk Web: TCP 8000
- Splunk management: TCP 8089 (do not expose broadly)

Later terminal evidence from the Ubuntu VM shows:
- `ens33`: `192.168.142.128/24` (DHCP/NAT-side interface)
- `ens37`: `192.168.90.20/24` (host-only interface at the time of capture)
- Default route via `192.168.142.2`

These are different network plans. **Do not assume 192.168.10.130 is still the active Ubuntu address.** The currently configured forwarder destination and the Windows/Kali addresses must be checked before forwarding or Caldera configuration is changed.

Ubuntu commands:
```bash
ip -br addr
ip route
```

Windows PowerShell:
```powershell
ipconfig /all
```

Kali terminal:
```bash
ip -br addr
ip route
```

Record both the local VM adapter addresses and Tailscale IPv4 addresses. For lab traffic intended to use Tailscale, test peer reachability by Tailscale IP/hostname instead of requiring all VMs to share one VMware subnet.



## 2A. Windows Server 2019 ISO and VM installation

The earlier supplied PDF mentions Windows Server 2022, but the requested target for this build documentation is **Windows Server 2019**. Use a genuine evaluation ISO from Microsoft's Evaluation Center; do not download repackaged ISOs from third-party sites.

- Official download portal: https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019
- User-provided installation walkthrough: https://youtu.be/hMnsgTc0Xvk?si=PuO0QfwaLMNDgZQn

VM creation procedure (VMware Workstation):
1. Create a new virtual machine and select the Windows Server 2019 ISO as its installer image.
2. Use a descriptive name such as `Windows-Server-2019-SOC`.
3. Assign resources according to the actual host capacity; the source guide suggests 2 vCPU and 2–4 GB RAM, with 40–60 GB disk as a starting point. These are reference values, not a claim about the VM's current allocation.
4. Choose the VMware network adapter mode that provides the required internet access and/or local management. Tailscale provides the intended cross-VM overlay once all peers are logged in.
5. Boot the ISO, select language/keyboard, choose Install now, select the required Windows Server 2019 edition with Desktop Experience if a GUI is needed, accept the license, and choose Custom installation.
6. Select the VM's virtual disk, complete setup, set a strong unique Administrator password, and sign in.
7. Install VMware Tools in the Windows Server guest:
   - In VMware Workstation, select the Windows Server VM and choose **VM → Install VMware Tools** (or **Reinstall VMware Tools**).
   - In Windows, open the mounted VMware Tools DVD drive.
   - Run `setup64.exe` as Administrator and complete the installation wizard.
   - Restart Windows when prompted.
   - In elevated PowerShell, run `Get-Service VMTools` and confirm the service is **Running**.
   - Test clipboard copy/paste between the host and guest. Do not mark guest integration complete until both service status and a harmless copy/paste test succeed.
8. Install Windows updates, set a clear hostname, and capture the OS build and network configuration.

Do not claim the current target is definitely Server 2019 until the Windows About/`winver` screenshot confirms it. The previously supplied PDF says Server 2022; this runbook records the user's requested 2019 target and flags that evidence check.

## 3. VMware virtual disk and Ubuntu filesystem

### 3.1 Observed disk state

The most recent supplied terminal output showed:
- Virtual disk `/dev/sda`: approximately 30 GiB.
- Root partition `/dev/sda2`: approximately 20 GiB, ext4, mounted at `/`.
- Unallocated space after partition 2: approximately 10.7 GiB.
- `df -h`: root filesystem had only about 1.0 GiB available and was 95% used.

This explains why Splunk still warned about low disk space: increasing the VMware virtual disk capacity does not automatically expand the Linux partition or ext4 filesystem.

### 3.2 Safe expansion procedure — pending execution evidence

Before changing partitions, shut down the VM and take a VMware snapshot/backup. Boot Ubuntu and re-check the device names; do not assume they remain identical.

```bash
lsblk -f
sudo parted /dev/sda print free
df -h /
```

If `/dev/sda2` is still the root ext4 partition and free space immediately follows it, install the growpart utility if needed:

```bash
sudo apt update
sudo apt install -y cloud-guest-utils
```

Then expand partition 2 and the ext4 filesystem:

```bash
sudo growpart /dev/sda 2
sudo resize2fs /dev/sda2
```

Validate:

```bash
lsblk
df -h /
sudo parted /dev/sda print free
```

Expected result: partition 2 and filesystem size increase to use the available virtual disk space, and free space on `/` increases. If any command reports an error, stop and capture the exact output; do not continue with guessed device names.

### 3.3 Splunk disk-space incident

Splunk displayed these warnings on 1 January 2027:
- Minimum free disk space of 5000 MB reached for `/opt/splunk/var/run/splunk/dispatch`.
- The index processor paused because root `/` had about 1792 MB free, below the 5000 MB minimum.
- Writes to `/opt/splunk/var/lib/splunk/audit/db` could not safely proceed.
- Splunk skipped internal audit events because a downstream queue was not accepting data.

A subsequent Ubuntu `df -h` output showed approximately 1003 MB available on `/`. Therefore indexing health must be rechecked after filesystem expansion; do not assume the warning cleared just because the virtual disk was increased.

The following command was attempted:
```bash
sudo du -sh /opt/splunk/var/lib/splunk/*
```
It returned “No such file or directory”. The real active Splunk data path must be discovered rather than assumed. Use:
```bash
sudo du -xhd1 /opt/splunk/var 2>/dev/null | sort -h
sudo du -xhd1 /opt/splunk 2>/dev/null | sort -h
sudo du -xhd1 /var 2>/dev/null | sort -h
```
Do not delete Splunk buckets, dispatch data, or indexed files manually. First identify the actual space consumer and preserve required evidence.

A separate warning reported an empty `allowedDomainList` in `alert_actions.conf`. This is a Splunk email-alert restriction/security configuration issue, not the cause of the disk/indexing pause. Configure allowed email domains in Splunk Web → Settings → Email Settings, if email alerts are used.

## 4. Splunk Enterprise on Ubuntu

### 4.1 Recorded installation facts

- OS: Ubuntu 24.04.3 LTS, x86_64.
- Package: Splunk Enterprise 10.9.0.3 Linux amd64 Debian package.
- Package directory: `~/splunk-install`.
- Package size shown: approximately 1.6 GiB (1,683,583,204 bytes).
- Recorded MD5: `5320f0e47e87a8028c462f88f879ba84`.
- Installed using: `sudo apt install ./splunk.deb`.
- Package check showed `Status: install ok installed`, version `10.9.0.3`, architecture `amd64`.
- Installation directory: `/opt/splunk`, owned by `splunk:splunk`.

MD5 is retained as historical evidence only; use the publisher's currently recommended integrity verification method when downloading a fresh package.

### 4.2 Validate installation and service

```bash
dpkg -s splunk | grep -E 'Status|Version|Architecture'
sudo /opt/splunk/bin/splunk version
sudo /opt/splunk/bin/splunk status
sudo systemctl status Splunkd --no-pager
```

The first startup may require accepting the license and creating the Splunk administrator account. Do not place credentials in GitHub, terminal screenshots, or shared notes.

### 4.3 Web and receiving configuration

- Splunk Web default port: TCP 8000.
- Forwarder receiving port used by the project: TCP 9997.
- Management port: TCP 8089; keep it restricted.

In Splunk Web, configure receiving under Settings → Forwarding and receiving → Configure receiving → New Receiving Port → 9997.

Validate listeners:
```bash
sudo ss -lntp | grep -E ':9997|:8000|:8089'
```

Open Splunk Web using the **current** Ubuntu host-only address:
`http://<CURRENT-UBUNTU-LAB-IP>:8000`

## 5. Splunk Universal Forwarder on Windows Server

### 5.1 Installation

The forwarder is reported installed on the Windows Server target. The default installation path is:
`C:\Program Files\SplunkUniversalForwarder`

Validate in elevated PowerShell:
```powershell
Get-Service SplunkForwarder
$UF = 'C:\Program Files\SplunkUniversalForwarder'
Test-Path "$UF\bin\splunk.exe"
```

The exact installer filename/version and installation wizard screenshots are still needed for a complete reproducible record.

### 5.2 Inspect configuration before changing it

```powershell
Get-Content "$UF\etc\system\local\inputs.conf" -ErrorAction SilentlyContinue
Get-Content "$UF\etc\system\local\outputs.conf" -ErrorAction SilentlyContinue
& "$UF\bin\splunk.exe" btool inputs list --debug
& "$UF\bin\splunk.exe" btool outputs list --debug
```

A previous `Test-Path` check reported that the inputs file was not present at the tested local path while outputs.conf was present. This does not prove that no inputs are configured: they may be supplied from another app/default directory. The effective `btool` output is the authoritative inspection step.

### 5.3 Forwarding destination

The supplied project deployment notes record an old output destination of `192.168.94.132:9997` being corrected to `192.168.10.130:9997`. That is historical configuration evidence only. Later Ubuntu terminal output showed `192.168.90.20` on ens37, so confirm the current address before changing outputs.conf.

Reference format:
```ini
[tcpout]
defaultGroup = lab

[tcpout:lab]
server = <CURRENT-UBUNTU-LAB-IP>:9997
```

Validate network and forwarder status:
```powershell
Test-NetConnection <CURRENT-UBUNTU-LAB-IP> -Port 9997
& "$UF\bin\splunk.exe" list forward-server
```

Ubuntu:
```bash
sudo ss -lntp | grep ':9997'
```

### 5.4 Windows event inputs

The approved baseline consists of:
- Application
- System
- Security
- Microsoft-Windows-Sysmon/Operational

Example Sysmon stanza (add only if it is not already present in the effective configuration):

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
renderXml = 1
index = main
```

Keep the existing approved index if it differs from `main`. Do not create duplicate channel stanzas. PowerShell Operational is not part of the current baseline.

A channel input does not enable Sysmon events by itself. Confirm Sysmon is installed, its service and configuration are active, the channel contains events, the forwarder can read it, and fresh events are searchable in Splunk.

## 6. Kali Linux and MITRE Caldera

Kali is the operator host for MITRE Caldera. The Windows Server is the single target endpoint. Project notes identify TCP 8888 as the Caldera service/agent communication port.

Validate the Kali service listener:
```bash
sudo ss -lntp | grep ':8888'
```

From Windows elevated PowerShell:
```powershell
Test-NetConnection <CURRENT-KALI-LAB-IP> -Port 8888
```

The command `python3 -m venv venv` followed by `source venv/bin/activate` was recorded in the conversation, indicating a Python virtual environment was created/activated. The exact Caldera repository, release, install command sequence, configuration, and service startup evidence have not yet been captured in the source material available for this guide. They must be added from screenshots or terminal history; do not invent a Caldera version or claim agent check-in without the Caldera Agents page evidence.

Capture:
- Caldera version / server startup.
- Operator web interface.
- Windows agent configuration method with secrets redacted.
- Agent online status.
- Infostealer operation name, selected abilities, timestamps, and per-ability results.
- Evidence of actual behavior on Windows and corresponding Splunk events.

## 7. Tailscale

Tailscale was installed on Kali, Windows Server, and Ubuntu. The Ubuntu service was previously active, version 1.106.6, but status showed “Needs login” at that time. Installation is not proof of tailnet membership or end-to-end connectivity.

Validation commands:
- Linux: `tailscale status`, `tailscale ip -4`, `tailscale ping <peer>`
- Windows: `tailscale status`, `tailscale ip -4`, `tailscale ping <peer>`

Remaining Phase 1 Tailscale/network validation was explicitly deferred. Keep this marked deferred, not completed or cancelled. Also keep the Tailscale overlay separate from the VM host-only forwarding path unless current routing evidence proves otherwise.

## 8. SOC operations and case studies

Use the general [SOC threat-hunting methodology](../threat-hunting.md) for data validation, baselining, hypothesis development, IOC analysis, and reporting.

Attack-specific procedures and findings are maintained separately. The current [Infostealer investigation case study](../case-studies/infostealer/README.md) is one example; it does not define the scope of the entire SOC platform.

See:
- [SOC threat-hunting methodology](../threat-hunting.md)
- [Detection engineering](../detection-engineering.md)
- [Windows telemetry deployment](windows-telemetry.md)
- [Infostealer investigation case study](../case-studies/infostealer/README.md)

## 9. Troubleshooting history

| Problem encountered | Root cause / evidence | Safe resolution or next step | Status |
|---|---|---|---|
| Splunk low disk warning | Root filesystem below Splunk's 5 GB minimum; only ~1 GB free in later `df -h` | Expand partition and ext4 filesystem; recheck Splunk indexing health | Pending final evidence |
| Virtual disk enlarged but root still ~20 GB | `lsblk` showed 30 GB disk but 20 GB root partition and 10.7 GB unallocated | Grow partition 2 and run resize2fs after snapshot | Pending |
| Index processor paused / audit events dropped | Splunk could not safely write audit index; downstream queue stopped accepting events | Restore disk headroom, confirm service/indexer recovery and fresh events | Pending |
| `du /opt/splunk/var/lib/splunk/*` path missing | Assumed data directory did not exist at that path | Discover actual directory with `du -xhd1` before cleanup | Pending |
| Forwarder running but telemetry incomplete | Service state alone does not prove inputs/outputs or ingestion | Inspect effective btool configuration and search fresh events | Pending |
| Old forwarder destination | Historical outputs.conf used 192.168.94.132; project notes say corrected to 192.168.10.130 | Verify against current Ubuntu address; do not blindly reuse historical IP | Needs current verification |
| Inputs file not found at local path | `Test-Path` false for tested local inputs.conf path | Inspect effective inputs with btool; config may be in another app/default location | Pending |
| Only network-interface logs visible | Event coverage may be limited by inputs, audit policy, channel permissions, or indexing | Inventory host/source/sourcetype/EventCode and validate required policies | Pending |
| Tailscale showed Needs login | Service installed/running but not authenticated at time of capture | Complete login and peer tests only when deferred network phase resumes | Deferred |
| Empty allowedDomainList warning | Email alert domain allowlist not configured | Configure allowed email domains if email alert actions are used | Separate security configuration item |

## 10. Screenshot evidence checklist

Use the checklist in [Screenshot Evidence Request](../evidence/screenshot-checklist.md). Capture the requested screens in sequence and redact passwords, tokens, private keys, browser data, public IPs if sensitive, and any personal data.

## 11. Acceptance criteria

Do not mark the lab deployment complete until:
- Current IP addresses and VM network paths are confirmed.
- Ubuntu root filesystem has sufficient free space.
- Splunk service is healthy and no longer reports paused indexing.
- Receiving TCP 9997 is listening.
- Universal Forwarder is running and points to the current SIEM address.
- Effective inputs are known and approved Windows channels are configured.
- Fresh Sysmon and Windows Event Log events are searchable in Splunk.
- Caldera agent check-in is evidenced where adversary emulation is in scope.
- At least one documented SOC hunt is run against real lab telemetry.
- Positive and benign test evidence is recorded for each detection claimed as validated.
- Deferred Tailscale work remains clearly labelled as deferred until separately validated.
