# 04 — File Integrity Monitoring

## Objective

Validate that Wazuh records file creation, modification, and deletion in a monitored directory and provides useful integrity and origin context.

## Methodology

I configured a dedicated directory on the endpoint and enabled who-data monitoring in the agent configuration.

```xml
<directories check_all="yes" whodata="yes">C:\SOC-Lab\FIM</directories>
```

After verifying that the who-data monitoring engine started, I created, modified, and removed a unique test file with PowerShell. I validated the original and modified file hashes.

```powershell
$p = 'C:\SOC-Lab\FIM\fim-whodata-test.txt'
Set-Content -Path $p -Value 'SOC-LAB-WHODATA-TEST'
Get-FileHash -Path $p -Algorithm SHA256
Add-Content -Path $p -Value 'SOC-LAB-FIM-MODIFIED'
Get-FileHash -Path $p -Algorithm SHA256
Remove-Item -LiteralPath $p
```

Search:
```
file.name: "fim-whodata-test.txt"
```

## Findings

| Activity | Finding severity | Evidence |
| --- | --- | --- |
| Creation | Low | New file registered |
| Modification | Medium | Size and hashes changed |
| Deletion | Medium | File removal recorded |

The test file grew from 22 to 44 bytes. The SHA-256 value changed after the modification, and the file's last known attributes were retained in the deletion finding. Who-data monitoring also provided process context for the operation.

## Supporting Evidence

![File modification and SHA-256 verification](../Screenshots/04-file-modified.png)

*Local PowerShell output used to verify the changed file hash.*

![File creation modification and deletion findings](../Screenshots/04-file-lifecycle.webp)

*All three stages of the file lifecycle were detected.*

![Expanded modification finding showing file name, size and PowerShell process](../Screenshots/04-whodata-process.png)

*Who-data evidence identifies powershell.exe (PID 8264) for the 44-byte modified file. The cropped view omits the operator account and SID.*

## Security Interpretation

FIM makes changes to monitored files visible and supports investigations into unauthorized modification, tampering, and deletion. Hash comparisons establish that content changed, while who-data information helps establish how a change occurred. The PowerShell process context and known filename match the expected test activity. On a real host I would check whether a comparable change was approved, who initiated it, and whether it affected sensitive files.

Monitor high-value paths and tune expected-change noise rather than alerting indiscriminately on every file.
