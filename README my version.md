# Windows-Service-Persistence-and-Abuse-Investigation
## Overview
### 1. What Are Windows Services?

Windows services are background processes managed by the Windows Service Control Manager (SCM).

They support operating-system functionality and application operations without requiring a user to remain logged in.

Examples include:

- Windows Event Log
- Windows Defender
- Windows Update
- Background Intelligent Transfer Service
- Third-party endpoint security services

Services can operate under different accounts, including LocalSystem, LocalService, NetworkService, and configured user accounts.

### 2. Why Are Services Relevant to Security?

Services are important from a security perspective because they can:

- Start automatically during system boot.
- Run without an interactive user session.
- Execute with elevated privileges.
- Launch configured executable files.
- Maintain access across system restarts.

An attacker with sufficient permissions may abuse service creation or modification to establish persistence or execute malicious code.

### 3. Service Configuration

A Windows service contains several important configuration attributes.

| Attribute | Purpose |
|---|---|
| Service Name | Internal service identifier |
| Display Name | Human-readable service name |
| State | Running or stopped |
| Start Mode | Automatic, Manual, or Disabled |
| Start Account | Account used by the service |
| Image Path | Executable or command used to launch the service |
| Process ID | Associated process ID when running |

These attributes provide the starting point for service investigation.

### 4. Service Registry Location

Windows stores service configuration under:

```text
HKLM\SYSTEM\CurrentControlSet\Services
```

Each service normally has a corresponding registry subkey.

Important values include:

- `ImagePath` – configured executable path.
- `ObjectName` – service account.
- `Start` – startup configuration.
- `Type` – service type.
- `FailureActions` – configured recovery behavior.
- `RequiredPrivileges` – privileges requested by the service.
- `ServiceSidType` – service security identifier configuration.

Registry information can help investigators understand how a service is configured and identify unexpected modifications.

### 5. Service-Related Event IDs

Windows event logs can provide evidence of service installation and state changes.

| Event ID | Log | Description |
|---|---|---|
| 7045 | System | A service was installed |
| 7036 | System | A service entered a particular state |
| 4697 | Security | A service was installed, when the relevant auditing is enabled |

Event availability depends on logging, audit configuration, retention, and the investigation time range.

An investigator should not interpret an empty query as proof that an activity never happened.

### 6. Potential Indicators Requiring Investigation

Examples of service characteristics that may justify further review include:

- Executables launched from temporary directories.
- Executables stored in user-writable locations.
- Unexpected service accounts.
- Unusual service names or display names.
- Unexpected automatic-start configurations.
- Unquoted executable paths with spaces.
- Recently created service executables.
- Unexpected changes to service registry values.
- Service installation events that cannot be tied to an approved change.

None of these characteristics independently proves malicious activity.

### 7. Investigation Methodology

A service investigation should follow a structured approach:

1. Establish the endpoint baseline.
2. Enumerate services and their configurations.
3. Review automatic-start services.
4. Examine executable paths and service accounts.
5. Inspect relevant service registry entries.
6. Review service installation and state-change events.
7. Correlate findings with process, file, and endpoint telemetry.
8. Document confirmed observations and unresolved leads.
9. Preserve evidence and its integrity.

### 8. Controlled Testing

A controlled service registration test can help an investigator understand how service configuration appears in Windows.

A safe test should:

- Use a clearly identifiable test service name.
- Avoid changing existing services.
- Avoid executing a payload.
- Verify the service configuration.
- Remove only the test service.
- Record whether expected telemetry was captured.

### 9. Key DFIR Principle

A service being automatic, running as LocalSystem, or using an unfamiliar name does not automatically make it malicious.

The correct approach is to correlate service configuration, executable legitimacy, registry data, event records, and endpoint behavior before reaching a conclusion.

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

## Lab Objectives

### Primary Objectives

By completing this lab, the investigator should be able to:

1. Understand the role of Windows Service Control Manager in managing background services.
2. Explain how service startup configurations can be abused for persistence.
3. Enumerate Windows services and extract their configuration attributes using PowerShell.
4. Differentiate between automatic, manual, and disabled service startup configurations.
5. Examine service executable paths and identify configurations that require further investigation.
6. Understand the security implications of services running under privileged accounts.
7. Locate and inspect Windows service configuration in the Registry.
8. Identify the purpose of Windows service-related event IDs 7045, 7036, and 4697.
9. Perform a controlled service registration exercise without executing the configured binary.
10. Verify service configuration, perform cleanup, and document the results.
11. Preserve collected evidence using structured exports and SHA256 hashes.
12. Distinguish between confirmed findings, potential indicators, and unverified assumptions.

### Expected Learning Outcomes

After completing the investigation, the learner should be able to:

- Conduct a basic Windows service inventory.
- Identify service configuration attributes relevant to persistence investigations.
- Explain why executable path and service account validation matter.
- Understand how service registry information supports endpoint investigations.
- Interpret empty event-query results without making unsupported conclusions.
- Document a controlled test and verify that its artifacts have been removed.
- Produce a concise, evidence-based DFIR investigation record.

### Scope Boundaries

This lab focuses on defensive investigation and controlled testing.

It does not involve:
- Deploying malware.
- Creating an operational persistence payload.
- Starting the controlled test service.
- Modifying existing Windows service configurations.
- Disabling security controls.
- Performing unauthorized changes to the endpoint.

## Lab Scenario

### Scenario

An endpoint security team is reviewing a Windows workstation after identifying the possibility that a background service may have been used to maintain persistence.

Windows services are legitimate components of the operating system and installed applications. However, their ability to start automatically, execute under privileged accounts, and launch configured binaries makes them a potential target for abuse.

The analyst is tasked with examining the workstation's service configuration and determining whether the available evidence reveals any service-related activity that requires further investigation.

### Investigation Assignment

The analyst must establish a baseline of the endpoint's service configuration and examine the following areas:

- Existing Windows and third-party services.
- Services configured for automatic startup.
- Service executable paths and execution accounts.
- Service configuration stored in the Windows Registry.
- Windows event records associated with service installation and state changes.

The analyst must also understand the limitations of event-log evidence. Missing records should be documented accurately rather than interpreted as proof that an activity did not occur.

### Controlled Validation Exercise

To understand how service registration appears on a Windows endpoint, the analyst performs a harmless controlled test.

A uniquely named service is registered with a Manual startup configuration and a standard Windows executable path.

The service must remain stopped throughout the exercise. Its configuration is recorded, and the analyst searches for corresponding service installation events.

Once validation is complete, the test service is deleted and its removal is verified.

No existing service is modified, and no payload is executed.

### Expected Deliverables

The investigation should produce:

1. A baseline record of the endpoint and selected security services.
2. A complete Windows service inventory.
3. An inventory of automatic-start services.
4. A service executable path review.
5. A Windows service registry inventory.
6. Service-related event-log query results.
7. Evidence of the controlled service registration and cleanup.
8. An evidence inventory and SHA256 hash manifest.
9. An investigation report that distinguishes confirmed observations from unresolved questions.

### Investigation Success Criteria

The investigation is considered complete when service enumeration, registry inspection, event-log review, controlled registration, cleanup, and evidence documentation have been performed.

The objective is not to label an unfamiliar service as malicious without supporting evidence. It is to develop a repeatable investigation process that allows a SOC or DFIR analyst to identify suspicious service behavior, validate available telemetry, and preserve findings for further analysis.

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

