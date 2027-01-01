# 01 — Failed Windows Authentication

## Objective

Verify that Wazuh collects Windows authentication failures and presents enough context for a SOC analyst to triage them.

## Methodology

On the Windows endpoint, I used **Run as different user** against a benign application with a unique, nonexistent lab username, `SOC-LAB-TEST`. The logon was rejected. I verified the underlying Windows Security event and searched Wazuh Threat Hunting for event 4625.

Example search:
```
event.code: "4625" and user.target.name: "SOC-LAB-TEST"
```

## Findings

| Field | Observed value |
| --- | --- |
| Endpoint | SOC-WIN10 |
| Windows event ID | 4625 |
| Target username | SOC-LAB-TEST |
| Outcome | Authentication failure |
| Logon type | 2 — interactive |
| Source | ::1 — IPv6 loopback |
| Substatus | 0xC0000064 — username does not exist |
| Wazuh finding | Logon failed - SOC-LAB-TEST |
| Finding severity | Low |

## Supporting Evidence

![Failed authentication finding in Wazuh](../Screenshots/01-failed-logon.webp)

*Wazuh finding for the controlled authentication failure.*

![Native Windows Event 4625 showing logon type 2, target user, failure substatus, and loopback address](../Screenshots/01-native-logon-detail.png)

*Native Windows evidence. The initiating account name and SID have been masked; the test target and event context remain visible.*

## Security Interpretation

The interactive logon type, loopback source, and unknown-username substatus point to a local rejected request against a nonexistent account. That context matters more than the rule title. I would look for repeated failures or a subsequent successful logon before escalating an unexplained event.

Wazuh maps this finding to [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) and [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/). T1110 is relevant to repeated guessing patterns, but I would not assign T1078 to this specific event: the target was nonexistent, and the authentication failed.

This investigation established the event type later used in the [custom correlation monitor](07-logon-correlation.md).
