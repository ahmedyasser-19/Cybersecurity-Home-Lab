# Screenshot Evidence Archive

## Existing archive

The 24 screenshots prepared from the conversation are grouped by evidence category. The renamed archive is available locally as `lab-screenshots-renamed.zip`; its contents are organized for the folders below. The image binaries have **not yet been committed to this repository**; the directory README files currently document the intended destinations.

| Category | GitHub folder | Count |
|---|---|---:|
| Infrastructure | `infrastructure/` | 5 |
| Splunk | `splunk/` | 5 |
| Tailscale | `tailscale/` | 3 |
| Telemetry | `telemetry/` | 3 |
| Windows | `windows/` | 8 |
| **Total** | | **24** |

### Infrastructure
- `infrastructure/kali_desktop_with_terminal.jpg`
- `infrastructure/kali_linux_desktop.jpg`
- `infrastructure/kali_vm_settings.jpg`
- `infrastructure/ubuntu_desktop_environment.jpg`
- `infrastructure/ubuntu_vm_settings.jpg`

### Splunk
- `splunk/splunk_home_dashboard.jpg`
- `splunk/splunk_initial_startup_terminal.jpg`
- `splunk/splunk_login_page.jpg`
- `splunk/splunk_service_status_terminal.jpg`
- `splunk/ubuntu_splunk_server_status.jpg`

### Tailscale
- `tailscale/tailscale_admin_machines.jpg`
- `tailscale/windows_tailscale_ipv4_address.jpg`
- `tailscale/windows_tailscale_status_redacted.jpg`

### Telemetry
- `telemetry/splunk_data_summary_hosts.jpg`
- `telemetry/splunk_sysmon_event_details.jpg`
- `telemetry/splunk_sysmon_search_results.jpg`

### Windows
- `windows/splunk_universal_forwarder_service.jpg`
- `windows/windows10_desktop_environment.jpg`
- `windows/windows10_vm_settings.jpg`
- `windows/windows_configuration_or_script_view.jpg`
- `windows/windows_directory_listing.jpg`
- `windows/windows_powershell_diagnostics_01.jpg`
- `windows/windows_powershell_diagnostics_02.jpg`
- `windows/windows_server2019_version.jpg`

## Upload and review rules

1. Extract the renamed archive and upload each image to the matching folder above.
2. Keep these descriptive filenames; do not rename them during upload.
3. Review screenshots with ambiguous content before citing them as evidence.
4. The Tailscale status screenshot is redacted; preserve that redaction.
5. New hunting/detection screenshots belong in `threat-hunting/` and `detections/` as specified in the relevant documentation.
6. A screenshot is supporting evidence, not proof that a component is fully validated.

## New evidence placeholders

The threat-hunting and detection documents define additional filenames for screenshots that still need to be captured. Do not create empty image files. Upload actual sanitized screenshots when the corresponding search/test has been performed.
