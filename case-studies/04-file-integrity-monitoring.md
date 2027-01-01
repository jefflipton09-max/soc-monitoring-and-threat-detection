# 04 — File Integrity Monitoring

## Objective

Validate that Wazuh records file creation, modification, and deletion in a monitored directory and provides useful integrity and origin context.

## Methodology

I configured a dedicated directory on the endpoint and enabled who-data monitoring in the agent configuration.

```xml
<directories check_all="yes" whodata="yes">C:\SOC-Lab\FIM</directories>
```

After verifying that the who-data monitoring engine started, I created, modified, and removed a unique test file with PowerShell. I compared the original hash recorded by Wazuh against the modified hash, verified the modified SHA-256 locally, and inspected the deletion finding.

```powershell
$p = 'C:\SOC-Lab\FIM\fim-whodata-test.txt'
Set-Content -Path $p -Value 'SOC-LAB-WHODATA-TEST'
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

The test file grew from 22 to 44 bytes. The creation finding recorded the initial SHA-256, and the modification finding records both hashes. The locally calculated modified hash matches Wazuh’s modified and deletion hashes. The deletion finding retains the last known 44-byte size and file path. Who-data monitoring also provides PowerShell process context.

| SHA-256 evidence | Value |
| --- | --- |
| Original (Wazuh creation finding) | `eeccfb5aaa562c6c8e02ed956939d9d2a152f99218c4753e7ed167d8fc39269d` |
| Modified (Wazuh finding and native PowerShell) / last known (deletion finding) | `bf5b84e3b218db370575dfa92a6257259819e0865c9c0e56af9fa1b066edb725` |

As a reproducibility check, recomputing SHA-256 for the documented test strings with Windows CRLF line endings yields the same two hashes. The retained native screenshot establishes the modified file’s hash; the original value is supported by the Wazuh creation and modification findings, not a separate native hash capture.

## Supporting Evidence

![Creation finding showing initial SHA-256](../Screenshots/04-created-hash.png)

*Initial hash recorded by Wazuh.*

![Modification finding with old and new hash and size](../Screenshots/04-modification-hash-transition.png)

*The modification finding’s event.reason records the 22-to-44-byte change and the old and new hashes.*

![File modification and SHA-256 verification](../Screenshots/04-file-modified.png)

*Local PowerShell output used to verify the changed file hash.*

![File creation modification and deletion findings](../Screenshots/04-file-lifecycle.webp)

*All three stages of the file lifecycle were detected.*

![Deletion finding showing last known SHA-256](../Screenshots/04-deleted-hash.png)

*The deletion finding preserves the same SHA-256 as the last modified file.*

![Deletion finding showing file name, path, size and PowerShell process](../Screenshots/04-deleted-attributes.png)

*The next portion of the deletion finding shows the retained path and size of 44 bytes, and identifies powershell.exe (PID 8264). The cropped view excludes the operator account and SID.*

## Security Interpretation

FIM makes changes to monitored files visible and supports investigations into unauthorized modification, tampering, and deletion. Hash comparisons establish that content changed, while who-data information helps establish how a change occurred. The PowerShell process context and known filename match the expected test activity. On a real host I would check whether a comparable change was approved, who initiated it, and whether it affected sensitive files.

Monitor high-value paths and tune expected-change noise rather than alerting indiscriminately on every file.
