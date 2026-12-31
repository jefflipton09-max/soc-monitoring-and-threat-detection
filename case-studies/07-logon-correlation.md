# 07 — Custom Repeated Windows Logon Failure Detection

## Objective

Develop and validate a correlation monitor capable of escalating repeated Windows logon failures while avoiding an alert from a small number of isolated failures.

## Methodology

### Detection Design

I used Wazuh's OpenSearch Alerting interface to create a **per-bucket monitor** named `SOC-LAB - Repeated Windows Logon Failures`.

| Setting | Value |
| --- | --- |
| Data source | `wazuh-findings-v5-*` |
| Event filter | Windows event code 4625 |
| Execution interval | 1 minute |
| Lookback | Rolling 10 minutes |
| Grouping | Source IP, Wazuh agent name, target username |
| Condition | At least 5 matching findings in the same bucket |
| Alert severity | 2 (high priority) |
| Actions | None; dashboard alert only |

The extraction query filters recent failed-logon findings and creates a composite bucket for each combination of `source.ip`, `wazuh.agent.name`, and `user.target.name`. The trigger evaluates the document count for each bucket.

```painless
params.count_var >= 5
```

I first verified the query against one controlled failure. The query returned a bucket for agent `SOC-WIN10`, target `SOC-LAB-CORR`, and source IP `::1` with a count of one.

![Successful query preview returning a single grouped failure](../Screenshots/07-bucket-query.webp)

*Query validation confirms the field names and grouping.*

The [monitor definition](../detection/repeated-windows-logon-failures.json) includes the extraction query and trigger condition from the tested monitor, with instance-specific IDs and UI metadata removed for documentation.

### Validation Plan

I used distinct nonexistent lab usernames to keep the test cases separate. All activity originated locally on the Windows VM. No real credentials were targeted.

| Test | Expected behavior | Observed behavior |
| --- | --- | --- |
| Three matching failures; SOC-LAB-CORR-BATCH | Do not trigger | 3 findings; 0 active alerts |
| Seven matching failures; SOC-LAB-CORR-POS | Trigger when count reaches 5 | 7 findings; 1 active severity-2 alert |

## Supporting Evidence

### Negative Test

![Three matching failed logon findings](../Screenshots/07-below-threshold.webp)

*Three low-severity findings for the below-threshold test.*

![Monitor showing zero active alerts](../Screenshots/07-no-active-alert.webp)

*The monitor remained below its trigger threshold.*

### Positive Test

![Seven distinct Windows event record IDs](../Screenshots/07-windows-record-ids.png)

*Native Windows Security log confirms seven distinct event 4625 records for the positive test.*

![Seven matching Wazuh failed-logon findings](../Screenshots/07-positive-findings.webp)

*Wazuh received seven matching low-severity findings.*

![Custom monitor showing one active severity-2 alert](../Screenshots/07-active-alert.webp)

*The monitor triggered at 11:45 AM EST on December 31, 2026.*

## Findings

The native Windows events occurred between 11:42:46 and 11:43:15 AM EST. The matching Wazuh findings appeared between approximately 11:43:43 and 11:44:14 AM. The correlation monitor showed one active alert at 11:45 AM.

Together, the native event record IDs, Wazuh findings, and monitor result establish the collection-to-detection workflow for the controlled positive test. The below-threshold test established that three findings alone did not produce an active alert.

## Security Interpretation

Repeated authentication failures can be associated with [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/). Correlation can help prioritize investigation rather than treating every individual failed logon as equally urgent. An analyst should review the source, target, other authentication activity, and any subsequent successful sign-in before determining whether the pattern represents an attack.

## Detection Limitations

- The lab threshold was chosen for a controlled demonstration, not tuned using production baselines.
- The monitor counts finding documents, not explicitly deduplicated native event IDs. The seven positive-test findings matched seven distinct native records in this test.
- The composite groups on an exact source, agent, and target combination. Distributed attempts, password spraying across usernames, and missing grouping fields can evade this particular condition.
- The monitor evaluates a rolling window, so results depend on timely ingestion and accurate timestamps.
- No external notification, automatic blocking, or active response was configured.
- The original monitor was validated; importing the edited reference JSON into another deployment was not tested.
