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
| Source | Local loopback |
| Wazuh finding | Logon failed - SOC-LAB-TEST |
| Finding severity | Low |

## Supporting Evidence

![Failed authentication finding in Wazuh](../Screenshots/01-failed-logon.webp)

*Wazuh finding for the controlled authentication failure.*

## Security Interpretation

A 4625 event establishes that a sign-in attempt failed. It does not establish successful access, compromise, or brute force on its own. Repeated failures involving the same username, host, or source are useful signals for additional investigation. Wazuh associates authentication-related findings with techniques such as [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) and [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/), but in this case the activity was intentional and local.

This investigation established the event type later used in the [custom correlation monitor](07-logon-correlation.md).
