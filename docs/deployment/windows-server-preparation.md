# Windows Server Preparation: VMware Tools, Tailscale, Chrome, Caldera Agent, and Splunk Forwarding

> For this isolated, authorized home lab. Keep Windows Firewall and Microsoft Defender enabled. Prefer narrowly scoped rules over disabling protections.

## 1. What the submitted screenshots establish

The screenshots show:
- VMware Workstation library entries for Kali Linux, Windows Server 2019, and Ubuntu.
- Windows desktop identifies Windows Server 2019 Datacenter Evaluation, build 17763; 179 evaluation days were displayed at capture time.
- Windows VM settings shown: 4 virtual processors, 2 GB RAM, 25 GB disk, NAT.
- Kali VM settings shown: 2 virtual processors, 2 GB RAM, approximately 80.1 GB disk, NAT.
- Ubuntu VM settings shown: 2 virtual processors, 6 GB RAM, 30 GB disk, NAT; it was powered off in that settings screenshot.

These are observations at screenshot time, not guaranteed current settings. They do not prove Tailscale login, peer connectivity, Caldera installation, agent check-in, or Splunk ingestion.

### Resource recommendation

Keep Ubuntu at 6 GB RAM for Splunk if the physical host can support it. Windows is shown with 2 GB; 4 GB is a more comfortable target for Server plus the Universal Forwarder and Caldera agent, if host capacity permits. Kali is shown with 2 GB. Avoid increasing all VMs simultaneously on a constrained host. Shut down a VM before changing its virtual hardware, then record and validate the new allocation.

## 2. VMware NAT and Tailscale

The screenshots show NAT adapters. NAT can provide outbound internet access. Tailscale is an overlay network: authenticated peers can communicate without sharing one fixed VMware subnet. Keep the approved NAT adapter unless the lab owner intentionally changes the design. Tailscale installation alone does not prove authentication or connectivity.

Linux (Kali and Ubuntu):
~~~bash
ip -br addr
ip route
tailscale status
tailscale ip -4
sudo tailscale up
~~~

Run sudo tailscale up only when the machine is not authenticated; complete the interactive login. Then record the address returned by tailscale ip -4.

Windows Server, elevated PowerShell:
~~~powershell
Get-NetIPConfiguration
tailscale status
tailscale ip -4
~~~

If the CLI is not in PATH:
~~~powershell
& "$env:ProgramFiles\Tailscale\tailscale.exe" status
& "$env:ProgramFiles\Tailscale\tailscale.exe" ip -4
~~~

Record the Tailscale IPv4 address of each VM. Do not publish auth keys or sensitive login URLs.

### Validate peer and service reachability

From Windows, test Ubuntu/Splunk:
~~~powershell
tailscale ping <UBUNTU_TAILSCALE_IP>
Test-NetConnection <UBUNTU_TAILSCALE_IP> -Port 9997
~~~

Test Kali/Caldera only after the Caldera service is running:
~~~powershell
tailscale ping <KALI_TAILSCALE_IP>
Test-NetConnection <KALI_TAILSCALE_IP> -Port 8888
~~~

A successful ping does not prove that an application port is listening. A successful TCP test does not prove events are indexed.

## 3. VMware Tools and clipboard

### Windows Server guest

1. In VMware Workstation select the running Windows VM.
2. Choose VM → Install VMware Tools (or Reinstall VMware Tools).
3. In Windows open the mounted VMware Tools CD/DVD and run setup64.exe as Administrator.
4. Complete setup and reboot if requested.
5. Validate in elevated PowerShell:

~~~powershell
Get-Service VMTools
~~~

The service should exist and be Running. Test copy/paste; guest isolation settings and host policy can also affect clipboard integration.

### Ubuntu guest

~~~bash
sudo apt update
sudo apt install -y open-vm-tools open-vm-tools-desktop
sudo systemctl enable --now vmtoolsd
systemctl status vmtoolsd --no-pager
~~~

Log out/in or reboot if desktop clipboard integration does not appear.

### Kali guest

~~~bash
sudo apt update
sudo apt install -y open-vm-tools open-vm-tools-desktop
sudo systemctl enable --now vmtoolsd
systemctl status vmtoolsd --no-pager
~~~

Reboot or log out/in, then test clipboard integration. Do not claim success until copy/paste is tested.

## 4. Install Google Chrome on Windows Server 2019

Use Google's official enterprise MSI source. Run in elevated PowerShell:

~~~powershell
$Installer = Join-Path $env:TEMP 'GoogleChromeStandaloneEnterprise64.msi'
$Url = 'https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi'
Invoke-WebRequest -Uri $Url -OutFile $Installer
Start-Process msiexec.exe -ArgumentList "/i `"$Installer`" /qn /norestart" -Wait
~~~

Validate:
~~~powershell
$Chrome = @(
  "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
  "$env:ProgramFiles(x86)\Google\Chrome\Application\chrome.exe"
) | Where-Object { Test-Path $_ } | Select-Object -First 1

if ($Chrome) { & $Chrome --version } else { Write-Error 'Chrome executable not found; inspect MSI installation result.' }
~~~

Do not disable Internet Explorer Enhanced Security Configuration or other browser protections just to make browsing easier. Keep Chrome updated.

## 5. Windows Firewall and Microsoft Defender

Do not turn off Windows Firewall or Microsoft Defender globally. A blanket disablement weakens the target and removes useful defensive controls. Keep Defender real-time protection and Firewall enabled.

Inspect current state in elevated PowerShell:
~~~powershell
Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled
~~~

Windows normally initiates an outbound connection to Ubuntu TCP 9997, so it usually does not need an inbound 9997 rule. Caldera agent direction and port depend on the generated agent command and Caldera configuration. Verify before creating a rule.

If an inbound rule is genuinely required, scope it to the Kali Tailscale peer and the verified port:
~~~powershell
New-NetFirewallRule -DisplayName 'Lab - Caldera agent (scoped)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort <REQUIRED_PORT> -RemoteAddress <KALI_TAILSCALE_IP> -Profile Domain,Private
~~~

Use this only if the documented agent communication direction requires inbound traffic. Do not guess the port. Review/remove the temporary rule after testing:
~~~powershell
Get-NetFirewallRule -DisplayName 'Lab - Caldera agent (scoped)'
Remove-NetFirewallRule -DisplayName 'Lab - Caldera agent (scoped)'
~~~

If Defender blocks a verified lab agent, inspect Protection History and the detection details first. Do not add broad exclusions or disable real-time protection. Any approved temporary exception must be limited to the exact lab artifact/path, documented, and removed immediately after the test. Prefer supported allowlisting of a trusted test artifact.

## 6. Install and configure Splunk Universal Forwarder

Download the Windows 64-bit Universal Forwarder from the official Splunk page:
https://www.splunk.com/en_us/download/universal-forwarder.html

During installation, configure the receiver as the Ubuntu Splunk Tailscale IP only after Tailscale authentication and TCP reachability have been validated. Use TCP 9997 if Splunk Enterprise is listening there. Do not use Splunk Web 8000 or management 8089 as the forwarding destination.

### Obtain the correct Ubuntu Tailscale IP

On Ubuntu:
~~~bash
tailscale status
tailscale ip -4
~~~

Copy the IPv4 address returned by tailscale ip -4. This must be the Ubuntu/Splunk address, not the Windows or Kali address.

### Test before configuring the forwarder

Windows elevated PowerShell:
~~~powershell
Test-NetConnection <UBUNTU_TAILSCALE_IP> -Port 9997
~~~

Expected: TcpTestSucceeded : True. If false, stop and troubleshoot Tailscale peer status, the Splunk receiver listener, routing, and firewall.

### Configure forwarding destination

Inspect effective configuration first:
~~~powershell
$UF = 'C:\Program Files\SplunkUniversalForwarder'
& "$UF\bin\splunk.exe" btool outputs list --debug
~~~

If there is no existing approved forwarding group, this is a reference stanza:
~~~ini
[tcpout]
defaultGroup = lab

[tcpout:lab]
server = <UBUNTU_TAILSCALE_IP>:9997
~~~

Add it only after reviewing existing settings; do not overwrite an existing configuration blindly. Restart and validate:
~~~powershell
& "$UF\bin\splunk.exe" restart
Get-Service SplunkForwarder
& "$UF\bin\splunk.exe" list forward-server
~~~

On Ubuntu:
~~~bash
sudo ss -lntp | grep ':9997'
~~~

In Splunk Search, verify fresh events:
~~~spl
index=* earliest=-15m
| stats count by host source sourcetype
| sort - count
~~~

The forwarder's destination is the Ubuntu Splunk receiver Tailscale IP.

## 7. Deploy the MITRE Caldera Windows agent

The agent command is generated by the running Caldera instance and depends on its version, server address, transport, port, and agent type. Do not use a generic or guessed agent script.

1. Start Caldera on Kali using the actual installation's documented launch method.
2. Open the Caldera web interface from an authorized lab machine.
3. Open the agent deployment/Sandcat instructions for the installed version.
4. Select the Windows agent and configured transport.
5. Set the server address to Kali's Tailscale IP only after peer connectivity is validated.
6. Copy the exact command generated by that Caldera instance.
7. Review it to ensure it points only to the lab Kali server, then execute it in elevated PowerShell on the Windows target.
8. Return to Caldera's Agents page and verify that the Windows agent checks in and appears online.
9. Record agent name, platform, group, last check-in, and operation per-ability results. Redact one-time tokens and sensitive URLs.

Pre-check from Windows:
~~~powershell
Test-NetConnection <KALI_TAILSCALE_IP> -Port 8888
~~~

Port 8888 is the project's previously recorded Caldera port; verify the actual listener and generated agent configuration before relying on it. Do not run an agent command unless the destination is your own Kali VM.

Only run the approved infostealer emulation abilities in the isolated lab. Do not use real credentials or collect actual browser secrets. Record each ability as succeeded, failed, or skipped. A green operation status alone does not prove credential access or exfiltration.

## 8. Post-deployment validation

- [ ] VMware Tools installed and clipboard copy/paste tested on each guest.
- [ ] Chrome installed and version verified on Windows Server.
- [ ] NAT internet connectivity checked.
- [ ] Tailscale authenticated on all three VMs.
- [ ] Three Tailscale IPv4 addresses recorded without exposing credentials.
- [ ] Windows-to-Ubuntu TCP 9997 test passed.
- [ ] Ubuntu Splunk receiver listening on TCP 9997.
- [ ] Forwarder lists the intended Ubuntu Tailscale receiver as active.
- [ ] Fresh Windows events searchable in Splunk.
- [ ] Windows-to-Kali Caldera port test passed.
- [ ] Caldera Windows agent appears online.
- [ ] Firewall and Defender remain enabled; temporary scoped exceptions are documented and removed.
- [ ] No secrets, browser databases, recovered credentials, or tokens committed to GitHub.
