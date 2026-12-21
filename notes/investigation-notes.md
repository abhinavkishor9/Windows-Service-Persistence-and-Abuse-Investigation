# Investigation Notes – Windows Service Persistence and Abuse

## 1. Investigation Details

| Field | Value |
|---|---|
| Investigation | Windows Service Persistence and Abuse |
| Date | 21 December 2026 |
| Hostname | DESKTOP-9MMM37V |
| Operating System | Windows 10 Pro |
| OS Build | 26300 |
| PowerShell | 7.7.1 |
| Workspace | `C:\EPP-EDR-Labs\Step03-Lab02` |
| Start Time | 07:54:34 |
| End Time | 08:05:48 |
| Duration | 11 minutes, 13.738 seconds |

## 2. Environment Baseline

The following security-related services were confirmed as running with Automatic startup:

| Service | Status | Startup Type |
|---|---|---|
| Sysmon64 | Running | Automatic |
| WazuhSvc | Running | Automatic |
| WinDefend | Running | Automatic |

The baseline was collected before the service investigation.

## 3. Service Enumeration

Collected the Windows service inventory using:

```powershell
$Services = Get-CimInstance Win32_Service
```

The inventory included:

- Service name
- Display name
- Current state
- Startup mode
- Service account
- Executable path
- Process ID

The complete inventory was exported to:

`evidence/services/service-inventory.csv`

Automatic-start services were separately exported to:

`evidence/services/automatic-services.csv`

### Observations

The inventory included Windows services, Microsoft services, third-party application services, endpoint security components, and virtualization-related services.

Examples observed included:

- Microsoft Defender services
- Sysmon64
- WazuhSvc
- Elastic Agent
- McAfee services
- VMware services
- Intel and other hardware-related services

These entries were treated as inventory observations. Their presence alone does not establish malicious activity.

## 4. Service Path Review

The investigation applied a targeted path filter for:

```text
\Users\
\Temp\
\AppData\
\Public\
```

The filter returned no matching entries.

The following artifacts were generated:

- `evidence/services/service-path-review.csv`
- `evidence/services/service-path-review.txt`

Both files were zero bytes.

### Interpretation

No service path matched the selected patterns during this review.

This does not establish that all service executable paths are safe. Other locations, including unusual directories, alternate drives, and unexpected executable names, would require separate validation.

A useful investigative approach is to compare each service's:

- Executable path
- Digital signature
- File hash
- File creation and modification timestamps
- Service account
- Startup configuration
- Parent process and related telemetry

## 5. Individual Service Review

The `ushupgradesvc` service was inspected as an example of deeper service analysis.

| Attribute | Observed Value |
|---|---|
| Service Name | ushupgradesvc |
| Display Name | Credential Vault Upgrade Service |
| State | Running |
| Startup Mode | Automatic |
| Service Account | LocalSystem |
| Process ID | 3100 |
| Executable | `C:\Windows\System32\bcmUshUpgradeService.exe` |

The service description identified it as a USH component upgrade service.

These properties were recorded as observations. The investigation did not perform a signature or hash validation of this executable.

## 6. Service Registry Inspection

Enumerated service registry entries under:

```text
HKLM\SYSTEM\CurrentControlSet\Services
```

The registry inventory was exported to:

`evidence/service-registry/service-registry-inventory.csv`

The `EventLog` service configuration was inspected.

Selected values:

| Registry Value | Observed Value |
|---|---|
| ImagePath | `C:\WINDOWS\System32\svchost.exe -k LocalServiceNetworkRestricted -p` |
| ObjectName | `NT AUTHORITY\LocalService` |
| Start | `2` |
| Type | `32` |
| ServiceSidType | `1` |
| Group | Event Log |

Additional configuration included required privileges and failure-action settings.

### Interpretation

The registry inspection demonstrated how Windows stores service execution and configuration information.

The values were documented as observed. No registry modification was performed on an existing service.

## 7. Windows Event Log Review

The following event IDs were queried from the investigation start time:

| Event ID | Log | Purpose |
|---|---|---|
| 7045 | System | Service installation |
| 7036 | System | Service state change |
| 4697 | Security | Service installation |

The following files were generated:

- `evidence/event-logs/service-system-events.csv`
- `evidence/event-logs/service-security-events.csv`

Both files were zero bytes.

### Finding

No matching records were returned by the selected queries during the investigation window.

This result must be interpreted carefully. Possible explanations include:

- No matching event was generated during the selected window.
- The relevant audit or logging configuration did not produce the expected event.
- The event was unavailable in the queried log or time range.

The available evidence does not establish which explanation applies.

## 8. Controlled Service Registration

A controlled service registration test was performed.

### Test Configuration

| Attribute | Value |
|---|---|
| Service Name | `LAB02_Service_Test` |
| Display Name | LAB02 Controlled Service Test |
| Binary Path | `C:\Windows\System32\cmd.exe` |
| Startup Type | Manual |
| Service Account | LocalSystem |
| Initial State | Stopped |
| Started | False |

The service was created with PowerShell:

```powershell
New-Service `
    -Name "LAB02_Service_Test" `
    -DisplayName "LAB02 Controlled Service Test" `
    -BinaryPathName "$env:WINDIR\System32\cmd.exe" `
    -StartupType Manual `
    -Description "Harmless service registration test for a controlled DFIR lab."
```

The service was then queried through CIM to verify its configuration.

### Event Validation

The investigation searched for the test service name in:

- System Event ID 7045
- Security Event ID 4697

Neither query returned a matching event.

The corresponding exported files were zero bytes.

**Important:** Service registration was confirmed through the service configuration query, but the expected installation event records were not captured in the available output.

## 9. Cleanup

The controlled service was removed using:

```powershell
sc.exe delete LAB02_Service_Test
```

The command returned:

```text
[SC] DeleteService SUCCESS
```

A subsequent lookup using `Get-Service` returned no service object.

### Cleanup Result

The controlled test service was removed successfully according to the command output and subsequent lookup.

No existing Windows service was modified.

## 10. Evidence and Integrity

The following evidence categories were collected:

| Evidence | Artifact |
|---|---|
| System information | `baseline/system-information.txt` |
| Security service status | `baseline/security-services.txt` |
| Complete service inventory | `services/service-inventory.csv` |
| Automatic services | `services/automatic-services.csv` |
| Service path review | `services/service-path-review.csv` |
| Service registry inventory | `service-registry/service-registry-inventory.csv` |
| System service events | `event-logs/service-system-events.csv` |
| Security service events | `event-logs/service-security-events.csv` |
| Controlled service configuration | `controlled-test/controlled-service.txt` |
| Controlled installation events | `controlled-test/` |
| Evidence inventory | `reports/evidence-inventory.csv` |
| SHA256 manifest | `reports/evidence-hashes.csv` |

SHA256 hashes were generated for the collected files.

Several event and path-review files were zero bytes. Their SHA256 value was:

```text
E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855
```

This is the standard SHA256 hash of an empty file.

These hashes document the state of the files at collection time; they do not prove that the expected telemetry was captured.

## 11. Final Assessment

### Confirmed

- Service inventory collection completed.
- Automatic-start service inventory generated.
- Targeted service path review completed.
- Service registry inventory generated.
- EventLog service registry configuration inspected.
- Controlled service registration succeeded.
- Controlled service remained stopped.
- Controlled service deletion succeeded.
- Evidence inventory and SHA256 manifest generated.

### Not Established

- Whether any existing service was malicious.
- Whether any service was being abused for persistence.
- Whether the empty event exports resulted from audit configuration, event availability, or absence of matching events.
- Whether every inventoried service executable was authentic and unmodified.
- Whether Sysmon recorded the controlled service registration.

## 12. Conclusion

The investigation established a baseline view of Windows service configuration and demonstrated a controlled service registration and cleanup workflow.

The main learning outcome was the importance of correlating service configuration, registry values, executable paths, service accounts, and event telemetry rather than relying on a single attribute to classify a service as malicious.
