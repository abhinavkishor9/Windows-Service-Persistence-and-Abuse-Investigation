# Investigation Timeline – Windows Service Persistence and Abuse

**Date:** 21 December 2026  
**Host:** DESKTOP-9MMM37V  
**Workspace:** `C:\EPP-EDR-Labs\Step03-Lab02`

## Timeline

| Time | Activity | Result |
|---|---|---|
| 07:53 | Investigation workspace and directory structure created | Directories created successfully |
| 07:54:16 | System information collected | Baseline saved |
| 07:54:28 | Security service status collected | Sysmon64, WazuhSvc, and WinDefend reported Running |
| 07:54:34 | Investigation start time recorded | Collection window started |
| 07:55:24 | Windows service inventory exported | `service-inventory.csv` generated |
| 07:55:40 | Automatic-start services exported | `automatic-services.csv` generated |
| 07:56:49 | Service path review saved as TXT | Zero-byte output |
| 07:57:06 | Service path review exported as CSV | Zero-byte output |
| 07:59:58 | Service registry inventory exported | Registry inventory generated |
| 08:02:00 | System events 7045 and 7036 queried | No matching records returned |
| 08:02:19 | Security event 4697 queried | No matching records returned |
| 08:03:58 | Controlled service configuration saved | Test service verified as stopped |
| 08:05:28 | Controlled service event searches exported | Both event files were empty |
| 08:05 | Controlled service deletion performed | DeleteService SUCCESS |
| 08:05:48 | Investigation end time recorded | Collection window closed |
| 08:05:48 | Evidence inventory and SHA256 manifest generated | Reports created |

## Investigation Window

| Field | Value |
|---|---|
| Start | 07:54:34 |
| End | 08:05:48 |
| Duration | 00:11:13.738 |

## Controlled Activity

The controlled service `LAB02_Service_Test` was registered with a Manual startup configuration and a `cmd.exe` binary path.

The service was verified as stopped and was never started.

The deletion command returned:

```text
[SC] DeleteService SUCCESS
```

A subsequent service lookup returned no service object.

## Telemetry Notes

- System Event IDs 7045 and 7036 returned no matching records in the selected investigation window.
- Security Event ID 4697 returned no matching records in the selected investigation window.
- The controlled-service event searches also returned empty results.
- Empty event exports are retained as evidence of the query results, not interpreted as proof that no service activity occurred.

## Final Status

- [x] Environment baseline collected
- [x] Service inventory generated
- [x] Automatic-start services reviewed
- [x] Targeted service path review performed
- [x] Service registry inventory generated
- [x] Event-log queries completed
- [x] Controlled service registered
- [x] Controlled service verified as stopped
- [x] Controlled service deleted
- [x] Evidence inventory generated
- [x] SHA256 hashes generated

**Investigation status:** Completed.
