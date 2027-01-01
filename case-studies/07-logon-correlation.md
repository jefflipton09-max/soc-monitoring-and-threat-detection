# 07 — Custom Repeated Windows Logon Failure Detection

## Objective

Develop and validate a correlation monitor that escalates repeated failed logons while avoiding alerts for activity below its selected threshold.

## Detection Design

I created a **per-bucket monitor** named `SOC-LAB - Repeated Windows Logon Failures` in Wazuh's OpenSearch Alerting interface.

| Setting | Value |
| --- | --- |
| Data source | `wazuh-findings-v5-*` |
| Event filter | Windows event code 4625 |
| Execution interval | 1 minute |
| Lookback | Rolling 10 minutes |
| Grouping | Source IP, agent name, target username |
| Threshold | At least 5 matching finding documents in the same bucket |
| Alert severity | 2 (high priority) |
| Actions | Dashboard alert only; no external notification or active response |

The extraction query groups events by `source.ip`, `wazuh.agent.name`, and `user.target.name` through a composite aggregation. The trigger evaluates the document count for each bucket:

```painless
params.count_var >= 5
```

Five failures in ten minutes is a deliberately simple lab threshold: it distinguishes a small number of isolated errors from repeated failures and permits controlled boundary testing. It is not a validated production baseline. I would tune it using legitimate error rates, authentication method, source context, asset sensitivity, and alert volume.

I first verified the query against one controlled failure. The result was a bucket containing one finding for SOC-WIN10, SOC-LAB-CORR, and source ::1.

![Initial query preview showing one grouped failed logon](../Screenshots/07-bucket-query.webp)

The [monitor JSON](../detection/repeated-windows-logon-failures.json) preserves the tested query and condition, with instance-specific IDs and UI metadata removed. The sanitized export was not separately imported.

## Test Methodology

The first session tested batches of three and seven matching failures. In a follow-up session I tested exactly four and five, retaining the original detection configuration.

On the isolated Windows endpoint, I invoked a benign application with a nonexistent local username and entered a dummy password. The operating system rejected the request. I repeated the command for each test case, checking the native record count rather than assuming one attempt always produces one event.

Example from the actual five-event test:

```powershell
runas /user:SOC-WIN10\SOC-LAB-CORR-FIVE notepad.exe
```

I used the following read-only query to confirm the number of Windows Security records and their distinct record IDs:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddMinutes(-10)} |
    Where-Object {$_.Message -like '*SOC-LAB-CORR-FIVE*'} |
    Select-Object TimeCreated,RecordId
```

For the below-threshold boundary, the same steps used `SOC-LAB-CORR-FOUR`. I stopped once the requested event count was reached. I then searched Threat Hunting → Findings for the corresponding event code and target username.

```
event.code: "4625" and user.target.name: "SOC-LAB-CORR-FIVE"
```

Each scenario used its own nonexistent test username, preventing failures for one target from being combined with those for another. These were local tests, not attempts to gain access to a real account.

## Results

| Test | Matching findings | Expected | Observed |
| --- | ---: | --- | --- |
| Original negative — SOC-LAB-CORR-BATCH | 3 | No alert | No active alert |
| Boundary negative — SOC-LAB-CORR-FOUR | 4 | No alert | No active alert |
| Boundary positive — SOC-LAB-CORR-FIVE | 5 | Alert | One active alert, severity 2 |
| Original positive — SOC-LAB-CORR-POS | 7 | Alert | One active alert, severity 2 |

### Exact boundary: four findings

![Four distinct Windows record IDs](../Screenshots/07-boundary-four-records.png)

*Native events recorded from 11:04:51 to 11:05:15 PM EST on December 31, 2026. [Full command output](../Screenshots/07-boundary-four-native.png).*

![Four matching low-severity findings](../Screenshots/07-boundary-four-rows.png)

*Four Wazuh findings for SOC-LAB-CORR-FOUR. [Full search](../Screenshots/07-boundary-four-findings.webp).*

![Full monitor showing zero active alerts and history ending at 11:10 PM](../Screenshots/07-boundary-four-monitor.webp)

*The monitor shows zero active alerts; its displayed history ends at 11:10 PM EST on December 31, after all four findings arrived. [Focused monitor overview](../Screenshots/07-boundary-four-status.png).*

### Exact boundary: five findings

![Five distinct Windows record IDs](../Screenshots/07-boundary-five-records.png)

*Native Windows events recorded from 11:11:05 to 11:11:17 PM EST. [Full command output](../Screenshots/07-boundary-five-native.webp).*

![Five matching low-severity findings](../Screenshots/07-boundary-five-rows.png)

*Five Wazuh findings for SOC-LAB-CORR-FIVE. [Full search](../Screenshots/07-boundary-five-findings.webp).*

![Active correlation alert at the five-failure boundary](../Screenshots/07-boundary-five-alert.png)

*The alert row shows a start time of 11:13 PM EST, Active state and severity 2. The [full monitor view](../Screenshots/07-boundary-five-monitor.webp) identifies the monitor and shows one active alert.*

![Extraction query response showing count 5 and the target, endpoint and source keys](../Screenshots/07-boundary-five-bucket.png)

*At approximately 11:18 PM, I ran the unchanged extraction query in preview. It returned one five-document bucket: SOC-LAB-CORR-FIVE, SOC-WIN10, and ::1. [Full query response](../Screenshots/07-boundary-five-query.webp). No monitor changes were saved.*

This rerun of the monitor’s own extraction query corroborates the expected triggering bucket; the alert row itself did not expose bucket keys in the interface. See the [triage report](triage-report.md) for the subsequent successful-logon search and disposition.

### Original validation

| Earlier evidence | Negative test | Positive test |
| --- | --- | --- |
| Findings list | [3 findings](../Screenshots/07-below-threshold.webp) | [7 findings](../Screenshots/07-positive-findings.webp) |
| Monitor result | [0 active alerts](../Screenshots/07-no-active-alert.webp) | [1 active severity-2 alert](../Screenshots/07-active-alert.webp) |
| Native Windows record IDs | — | [7 distinct records](../Screenshots/07-windows-record-ids.png) |

The original seven native events were recorded between 11:42:46 and 11:43:15 AM EST, and the alert began at 11:45 AM. The [record-level timestamp investigation](lab-validation.md#record-level-timestamp-investigation) explains why Wazuh document timestamps cannot be used to calculate ingestion latency from these screenshots.

## Security Interpretation

Repeated failures can be an indicator of [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/). I would triage the failed account, source, endpoint, time range, and subsequent successful logons before assigning incident severity. For this controlled scenario, the result demonstrates the intended detection behavior rather than unauthorized access.

A password spray attempts authentication across multiple usernames. This monitor's per-target grouping could miss that pattern. A complementary detection design would group on source and relevant authentication scope, then evaluate the number of distinct targeted users and attempts within a window. Both rules would need production baselining to limit noisy sources and legitimate failures.

## Detection Limitations

- This is a single-endpoint controlled lab, not a production-tuned detection.
- The monitor counts finding documents rather than deduplicated native event IDs. Counts matched distinct native records in the five- and seven-event positive tests; that does not guarantee deduplication in other cases.
- Grouping on an exact source, agent, and target combination can miss distributed attempts, password sprays, or documents with missing aggregation fields.
- The tested monitor uses `@timestamp`. The [record-level timestamp investigation](lab-validation.md#record-level-timestamp-investigation) identifies a possible rolling-window accuracy issue near the 10-minute boundary.
- Account lockout remained a separate unremediated control; no automatic blocking, notification, or active response was configured.
