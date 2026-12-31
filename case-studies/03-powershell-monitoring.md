# 03 — PowerShell Script Block Monitoring

## Objective

Collect PowerShell script block telemetry and validate a finding for a suspicious code-execution pattern without downloading or executing an external payload.

## Methodology

I enabled **Turn on PowerShell Script Block Logging** in Group Policy and configured the Wazuh agent to collect the PowerShell Operational event channel. The agent configuration was backed up before editing.

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

After restarting the agent, I verified event 4104 collection using a benign output marker. I then used a locally created PowerShell file in a controlled test of the execution pattern. The file contained only a Write-Output statement; the URI referenced the local filesystem, not a remote server.

Example telemetry query:
```
event.dataset: "powershell-operational" and event.code: "4104"
```

## Findings

| Field | Observed value |
| --- | --- |
| Windows event ID | 4104 |
| Data source | PowerShell Operational |
| Finding title | Downloaded text run as code (PowerShell) |
| Severity | High |
| Payload behavior | Benign text output from a local test file |
| Endpoint | SOC-WIN10 |

## Supporting Evidence

![High-severity PowerShell finding in Wazuh](../Screenshots/03-powershell-detection.webp)

*Wazuh identified the suspicious execution pattern during the controlled exercise.*

## Security Interpretation

Script block logging provides visibility into PowerShell code beyond the executable name. Executing fetched text as code is a useful pattern to investigate because it can be associated with [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) and transfer-related detections.

The test used a local file, so it did not demonstrate an external download, malware execution, or a compromise. The finding reflects the detected pattern. The temporary file was removed during final cleanup.
