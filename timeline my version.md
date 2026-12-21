# Investigation Timeline 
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

