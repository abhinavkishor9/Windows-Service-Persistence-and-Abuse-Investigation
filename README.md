# Windows Service Persistence and Abuse Investigation
## Overview

This lab investigates Windows services as a potential persistence and execution mechanism from a Digital Forensics and Incident Response (DFIR) perspective.

Windows services can execute automatically during system startup, operate under privileged service accounts, and launch executable files through configured service paths. Attackers may abuse these capabilities to establish persistence or execute code with elevated privileges.

The investigation focuses on understanding normal service configurations, identifying areas that require further review, examining service-related registry entries, and validating service installation telemetry through Windows event logs.

## Lab Environment

| Component | Details |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Operating System | Windows 10 Pro |
| OS Build | 26300 |
| PowerShell | 7.7.1 |
| Sysmon | Running |
| Wazuh Agent | Running |
| Microsoft Defender | Running |
| Workspace | `C:\EPP-EDR-Labs\Step03-Lab02` |
| Investigation Date | 21 December 2026 |

## Investigation Scope

The investigation covered:

- Windows service enumeration using `Win32_Service`.
- Identification of automatic-start services.
- Review of service executable paths and service accounts.
- Inspection of service configuration in the Windows Registry.
- Examination of selected Windows service-related event IDs.
- Controlled service registration and removal.
- Evidence inventory and SHA256 hash generation.

## Investigation Workflow

### 1. Environment and Baseline Collection

Collected operating-system information and the status of selected security services.

### 2. Service Enumeration

Collected service names, display names, execution states, startup modes, service accounts, executable paths, and process IDs.

Generated:
- `service-inventory.csv`
- `automatic-services.csv`

### 3. Service Path Review

Reviewed service executable paths against selected locations commonly worth investigating:

- User profile directories
- Temporary directories
- AppData directories
- Public directories

The path-filtered review returned no matching entries. This was a limited path-based check, not a complete assessment of service legitimacy.

### 4. Service Registry Inspection

Enumerated service registry subkeys under:

`HKLM\SYSTEM\CurrentControlSet\Services`

Inspected the `EventLog` service configuration, including:

- ImagePath
- ObjectName
- Start
- Type
- RequiredPrivileges
- ServiceSidType
- FailureActions

### 5. Windows Event Log Review

Queried the following events within the investigation window:

| Event ID | Log | Purpose |
|---|---|---|
| 7045 | System | Service installation |
| 7036 | System | Service state change |
| 4697 | Security | Service installation, when auditing is enabled |

The exported event files were empty. No matching records were returned during the selected investigation window.

### 6. Controlled Service Registration

Created a harmless test service:

| Attribute | Value |
|---|---|
| Service Name | `LAB02_Service_Test` |
| Display Name | LAB02 Controlled Service Test |
| Binary Path | `C:\Windows\System32\cmd.exe` |
| Startup Type | Manual |
| Service Account | LocalSystem |
| Initial State | Stopped |

The service was created only to examine service registration and configuration.

**The service was never started.** No executable payload was launched.

### 7. Cleanup and Evidence Preservation

Removed the controlled service using Service Control Manager.

The deletion command returned:

`[SC] DeleteService SUCCESS`

A subsequent service lookup returned no service object.

Generated:
- Evidence inventory
- SHA256 hash inventory
- Investigation start and end timestamps
- Investigation duration

## Key Findings

1. A Windows service inventory was successfully collected.
2. Automatic-start services were exported for review.
3. The selected path-based review returned no matching service paths.
4. The service registry inventory was collected, and the Windows Event Log service configuration was inspected.
5. No matching System 7045/7036 or Security 4697 records were returned in the selected investigation window.
6. The controlled service was successfully registered and verified as stopped.
7. The controlled service was successfully deleted.
8. Evidence inventory and SHA256 hash documentation were generated.

## Important Investigation Limitations

- An empty event export means no matching records were returned by the selected query. It does not establish that the complete event logs contain no service-related activity.
- The path review checked only selected directory patterns. It does not establish that every service executable is legitimate.
- A service running as LocalSystem is not inherently malicious.
- A service name, display name, startup mode, or executable path must be assessed in context.
- The controlled service was not executed, so this lab validates registration and cleanup rather than service execution behavior.
- Empty evidence files have the SHA256 hash associated with an empty file. Their existence does not indicate successful event collection.

## Skills Demonstrated

- Windows service enumeration
- Windows service configuration analysis
- Service persistence investigation
- Windows Registry inspection
- Windows Event Log analysis
- PowerShell-based evidence collection
- Controlled security testing
- Evidence integrity documentation
- DFIR investigation reporting

## Conclusion

This investigation demonstrated how Windows services can be examined as potential persistence and execution mechanisms.

It also reinforced an important DFIR principle: service configuration, event telemetry, and executable paths must be evaluated together. An unusual-looking configuration is an investigative lead, not proof of malicious activity.

The controlled registration and cleanup exercise provided a safe way to understand service creation without executing the test service.
