# SOC Alert Triage — Repeated Windows Logon Failures

**Scenario:** Controlled local authentication simulation  
**Investigation date:** December 31, 2026 (EST)  
**Disposition:** True positive for the intended detection condition — authorized lab activity  
**Incident escalation:** Not required for this controlled test

## Alert Summary

| Field | Observed value |
| --- | --- |
| Monitor | SOC-LAB - Repeated Windows Logon Failures |
| Trigger | 5 or more Windows logon failures in 10 minutes |
| Alert start | December 31, 2026, 11:13 PM EST |
| Alert severity | 2 |
| Endpoint | SOC-WIN10 |
| Target | SOC-LAB-CORR-FIVE (nonexistent test user) |
| Source | ::1 — IPv6 loopback |
| Matching findings | 5 |

The monitor displayed one active alert. The target and source are corroborated by the unchanged query preview, rather than a bucket field shown directly on the alert row.

![Alert started at 11:13 PM EST](../Screenshots/07-boundary-five-alert.png)

## Investigation Timeline

| Time (EST) | Evidence and action |
| --- | --- |
| 11:11:05–11:11:17 PM | Five rejected local RunAs requests; verified Windows Security event 4625 record IDs 66431, 66440, 66443, 66452 and 66455. |
| 11:11:08–11:11:18 PM | Five matching low-severity Wazuh findings for the test target. Findings timestamps cluster; the individual native records were not joined to measure ingestion latency. |
| 11:13 PM | Custom monitor generated one active severity-2 alert. |
| ~11:18 PM | Read-only extraction query returned exactly five documents in one bucket for the expected source, agent and target. |
| ~11:22 PM | Searched raw Wazuh events for successful logons for the same target over the last 24 hours; no results returned. |

### Checked for successful authentication

I investigated potential follow-on access by opening Discover, selecting the `wazuh-events-v5*` data view and searching the previous 24 hours:

```
event.code: "4624" and user.target.name: "SOC-LAB-CORR-FIVE"
```

![No successful logon results for the test target in the raw events data view](../Screenshots/07-no-successful-logon.webp)

The query returned no matches. This is evidence limited to the selected data view, field mappings, collected records, and time window; it is not proof that all authentication telemetry is complete.

## Triage Verdict

The evidence supports the expected local, denied authentication activity. The target was deliberately nonexistent, the source was loopback, and the native event count matched the five findings. The correlation monitor correctly escalated the grouped failures. No successful authentication was observed in the searched telemetry.

I would close the lab alert as an authorized simulation rather than a security incident. In a real SOC, an unexplained pattern would merit checking the account's existence and privilege, other affected users and hosts, source reputation and exposure, available authentication and process telemetry, any subsequent successful logon, and the approved activity record. Evidence of unauthorized access, a privileged target, or broader activity would raise the urgency for escalation.

The source-local grouping is useful for this pattern but is not a comprehensive brute-force or password-spray detection. The separate [account lockout assessment](06-vulnerability-configuration.md#remaining-account-lockout-controls) documents an unresolved preventive control.

[Return to the detection validation](07-logon-correlation.md) · [Return to project overview](../README.md)
