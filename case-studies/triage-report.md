# SOC Alert Triage — Repeated Windows Logon Failures

**Scenario:** Controlled local authentication simulation  
**Investigation date:** December 31, 2026 (EST)  
**Disposition:** Benign true positive — authorized lab simulation  
**Incident escalation:** Not required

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

[Full monitor evidence](../Screenshots/07-boundary-five-monitor.webp) · [Extraction query bucket](../Screenshots/07-boundary-five-bucket.png)

The monitor displayed one active alert. The target and source are corroborated by the monitor's own extraction query rerun in preview, not by a bucket field on the alert row.

## Investigation

- Matched five native Windows Security event 4625 records (IDs 66431, 66440, 66443, 66452 and 66455) to the five raw Wazuh events and corroborated the finding count. Windows recorded the events from 11:11:05 to 11:11:17 PM EST.
- Confirmed failed authentication evidence, a nonexistent test target, and local loopback source. The lab's deliberately repeated RunAs failures account for the observed behavior.
- Investigated inconsistent timestamps using the original Windows XML and record IDs. Two expanded findings matched the corresponding raw event timestamps, including one timestamp preceding the original Windows event. I used the original Windows event time for chronology. See the [record-level analysis](lab-validation.md#record-level-timestamp-investigation) for the comparison and its limitations.

### Successful authentication checks

In Discover, I used the raw events data view (`wazuh-events-v5*`), with a rolling last-24-hours time range for each search.

| DQL query | Result | Evidence |
| --- | ---: | --- |
| `event.code: "4624" and user.target.name: "SOC-LAB-CORR-FIVE"` | 0 | [Target search](../Screenshots/07-no-successful-logon.webp) |
| `event.code: "4624"` | 82 | [Positive control](../Screenshots/07-success-control-all.png) |
| `event.code: "4624" and wazuh.agent.name: "SOC-WIN10"` | 82 | [Endpoint control](../Screenshots/07-success-control-host.png) |
| `event.code: "4624" and wazuh.agent.name: "SOC-WIN10" and source.ip: "::1"` | 0 | [Source search](../Screenshots/07-success-control-loopback.webp) |
| `event.code: "4624" and user.target.name: "SYSTEM" and wazuh.agent.name: "SOC-WIN10"` | 74 | [Known-account positive control](../Screenshots/07-success-control-system.png) |

The zero-result target search was expected because the test account did not exist. I ran positive controls to verify that successful-logon records were collected and that filtering by endpoint and target username returned data. The counts were captured at different times, so the rolling windows are not identical.

I inspected one successful event: record 69184, created at 11:48:38 PM EST. The original XML identifies SYSTEM (NT AUTHORITY) and logon type 5; the normalized outcome is success and reason is Service. This is consistent with routine service authentication, not an interactive success for the test user. Its source address is absent in the original event (`IpAddress` is `-`). The source-filtered search therefore only excludes records explicitly matching `::1`, not all local successful logons.

[Expanded service logon evidence](../Screenshots/07-success-service-logon.png)

## Verdict and Escalation

**Benign true positive.** The threshold fired for the intended five denied logons, with native records, findings and the query bucket supporting the alert. The known local test activity accounts for the failures. I would close the lab alert without incident escalation.

For an unexplained production alert, I would investigate the user's existence and privilege, source exposure, related hosts and accounts, approved activity, and subsequent successful authentication. A privileged target, evidence of unauthorized access, or broader activity would increase escalation urgency. The [detection design](07-logon-correlation.md#detection-limitations) and [account lockout assessment](06-vulnerability-configuration.md#remaining-account-lockout-controls) document the remaining detection and preventive-control limitations.

[Return to the detection validation](07-logon-correlation.md) · [Return to project overview](../README.md)
