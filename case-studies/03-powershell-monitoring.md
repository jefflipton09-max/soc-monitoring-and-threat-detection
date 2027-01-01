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

Commands used for the controlled local-file test:

```powershell
Set-Content -Path C:\Users\Public\soc-lab-hello.ps1 -Value 'Write-Output "SOC-LAB-DETECTION-TEST"'
IEX (New-Object Net.WebClient).DownloadString('file:///C:/Users/Public/soc-lab-hello.ps1')
```

This intentionally exercised an execution pattern detected by the rule, using only the local benign test file and no external destination.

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

![PowerShell Operational finding message showing the exact locally sourced script block](../Screenshots/03-script-block-detail.png)

*The expanded finding shows the PowerShell Operational channel, script-block message, local file URI and process ID.*

## Security Interpretation

Script block logging provides visibility into PowerShell code beyond the executable name. Executing fetched text as code is a useful pattern to investigate because it can be associated with [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) and transfer-related detections.

The file URI is important context: it identifies the controlled local test instead of an external download. For an unexplained alert, I would inspect the script content, parent process, destination, and any resulting child processes or file writes. The temporary file was removed during final cleanup.
