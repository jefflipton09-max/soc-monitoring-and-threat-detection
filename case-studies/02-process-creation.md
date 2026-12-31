# 02 — Windows Process Creation

## Objective

Verify visibility into process execution and command-line arguments using native Windows security auditing.

## Methodology

I enabled successful Process Creation auditing and configured **Include command line in process creation events** in Group Policy under Computer Configuration → Administrative Templates → System → Audit Process Creation.

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
gpupdate /force
cmd.exe /c echo SOC-LAB-PROCESS-TEST
```

The unique marker was used in two controlled executions. I searched the raw Wazuh events data rather than relying on a security finding.

```
event.code: "4688" and process.command_line: *SOC-LAB-PROCESS-TEST*
```

## Findings

| Field | Observed value |
| --- | --- |
| Windows event ID | 4688 |
| Process | cmd.exe |
| Parent process | powershell.exe |
| Marker | SOC-LAB-PROCESS-TEST |
| Matching raw events | 2 |
| Data source | Wazuh events index |

## Supporting Evidence

![Command-line process auditing policy enabled](../Screenshots/02-command-line-policy.webp)

*Group Policy configuration enables command-line details.*

![Two matching raw process creation events](../Screenshots/02-process-creation.webp)

*The unique command-line marker is visible in the Windows events.*

## Security Interpretation

Process trees and command lines help analysts distinguish expected use from suspicious interpreter behavior. The records verified collection of process telemetry, not detection of an attack. This exercise used built-in Windows auditing rather than Sysmon.

Command-line logging can also expose sensitive arguments; production access to telemetry should be appropriately restricted.
