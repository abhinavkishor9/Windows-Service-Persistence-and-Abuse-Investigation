# Troubleshooting Notes – Windows Service Persistence and Abuse

## 1. PowerShell Service Enumeration

### Issue

Service information may be displayed differently depending on the cmdlet or output format.

### Resolution

Use CIM to retrieve structured service information:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State,
                  StartMode, StartName, PathName, ProcessId
```

For investigation work, export structured results to CSV instead of relying only on console output.

## 2. Service Path Review Returned Empty Results

### Observation

The path filter used:

```powershell
$_.PathName -match '\\Users\\|\\Temp\\|\\AppData\\|\\Public\\'
```

The resulting CSV and TXT files were zero bytes.

### Interpretation

No service executable path matched those specific patterns.

This is not proof that all services are legitimate. A suspicious service could use another directory, a system directory, or an alternate drive.

### Recommended Follow-up

Expand the review to include:

- Unusual executable directories
- Alternate drive locations
- Unquoted service paths
- Unexpected service accounts
- Recently created executables
- Invalid or unexpected digital signatures

## 3. Empty Windows Event Log Exports

### Observation

The following files were empty:

- `service-system-events.csv`
- `service-security-events.csv`
- `system-installation-event.csv`
- `security-installation-event.csv`

### Event IDs Queried

| Event ID | Log |
|---|---|
| 7045 | System |
| 7036 | System |
| 4697 | Security |

### Interpretation

The queries returned no matching records within the selected time range.

An empty CSV does not automatically mean that event logging is broken or that the event never occurred.

### Recommended Checks

1. Confirm the correct event log name.
2. Confirm the time range.
3. Check whether the relevant audit policy is enabled.
4. Verify that the event channel contains records.
5. Search a wider time range when appropriate.
6. Preserve the original empty output and document the limitation.

## 4. Controlled Service Registration

### Observation

The controlled service was registered successfully using `New-Service`.

The service configuration showed:

- Name: `LAB02_Service_Test`
- Startup type: Manual
- Service account: LocalSystem
- State: Stopped
- Started: False

### Important

The configured binary path was `C:\Windows\System32\cmd.exe`.

The service was intentionally never started. A service registration test does not require executing the configured binary.

Do not start the test service to force an event or validate execution.

## 5. Service Deletion

### Command

```powershell
sc.exe delete LAB02_Service_Test
```

### Result

```text
[SC] DeleteService SUCCESS
```

A subsequent `Get-Service` lookup returned no object.

### Troubleshooting Consideration

Windows may mark a service for deletion while handles remain open. If a service is not immediately absent:

1. Close applications or management tools holding service handles.
2. Query the service again.
3. Recheck after the relevant handle is released.
4. Do not repeatedly create services with the same name before confirming cleanup.

## 6. Understanding Service Accounts

### Observation

Several services were configured to run as LocalSystem.

### Interpretation

LocalSystem is a highly privileged service account, but its use is common for legitimate Windows and third-party services.

Do not classify a service as malicious based only on its service account.

Review the executable, publisher, service purpose, startup configuration, and associated telemetry.

## 7. Understanding Service Registry Values

The `EventLog` service registry key contained values such as:

- `ImagePath`
- `ObjectName`
- `Start`
- `Type`
- `RequiredPrivileges`
- `ServiceSidType`
- `FailureActions`

These values help explain how a service is configured.

Do not modify existing service registry values during a read-only investigation.

## 8. Empty-File SHA256 Hashes

### Observation

Several generated files had the same SHA256 value:

```text
E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855
```

### Explanation

This is the standard SHA256 hash of an empty file.

It is consistent with the zero-byte files in the evidence inventory.

A hash confirms the file's content at the time of hashing. It does not establish that the expected evidence was successfully collected.

## 9. Evidence Collection Best Practices

- Record the investigation start and end times.
- Preserve original command output.
- Export structured data where possible.
- Keep empty results instead of silently deleting them.
- Document the exact query and time range.
- Hash collected artifacts.
- Avoid changing existing service configurations.
- Separate confirmed observations from investigative leads.

## 10. Key Learning

Windows service investigation requires more than checking whether a service is running or configured for automatic startup.

A reliable assessment combines service configuration, executable validation, registry information, account context, event telemetry, and supporting endpoint evidence.
