# Lab Validation and Troubleshooting

## Time Synchronization

### Issue

During testing, the Windows guest clock lagged behind the Ubuntu server. On one comparison the difference was approximately 79 minutes; it later recurred at roughly 21 minutes. New findings could appear outside the dashboard's selected time range, creating the impression that events were not collected.

### Investigation and Resolution

1. Compare UTC time using `date -u` on Ubuntu and `(Get-Date).ToUniversalTime()` on Windows.
2. Inspect the Windows time source and service.
3. Confirm the VirtualBox guest integration service is installed and running; install the matching Guest Additions when it is missing.
4. Recheck time and broaden or refresh the dashboard's time window.
5. Confirm that previously generated account events are visible and that fresh test events arrive.

Subsequent comparisons showed alignment, and the custom monitor successfully evaluated the rolling ten-minute window. These spot checks are not measurements of a precise historical clock offset.

## Record-level timestamp investigation

During the original seven-failure test, the first and last finding timestamps appeared approximately 58–59 seconds later than the respective first and last Windows timestamps. Those original records were not individually matched, so the observed differences cannot establish ingestion latency.

During the five-failure boundary test, four Wazuh findings were displayed at about 11:11:08 PM, although two corresponding Windows events occurred later. I verified the current VM clocks against one another again; they agreed at the time of the check. I then compared the original Windows Security record IDs and times to raw Wazuh events in Discover.

The following table uses the original Windows XML `TimeCreated SystemTime` converted from UTC to EST (UTC−05:00). The native records were created on December 31, 2026 locally, corresponding to January 1, 2027 UTC. The displayed raw Wazuh `@timestamp` values are also EST. Times and signed differences are rounded to milliseconds from the stored values.

| Windows EventRecordID | Windows original time (EST) | Raw Wazuh @timestamp (EST) | Wazuh minus Windows (s) |
| --- | --- | --- | ---: |
| 66431 | 23:11:05.334 | 23:11:08.592 | +3.258 |
| 66440 | 23:11:08.191 | 23:11:08.592 | +0.400 |
| 66443 | 23:11:11.548 | 23:11:08.592 | **−2.956** |
| 66452 | 23:11:14.214 | 23:11:08.592 | **−5.622** |
| 66455 | 23:11:17.836 | 23:11:18.713 | +0.877 |

[Native Windows record IDs](../Screenshots/07-boundary-five-records.png) · [All five matched raw events and original XML timestamps](../Screenshots/07-timestamp-raw-records.webp)

For two records, I also expanded the corresponding findings and verified the same record ID and exact `@timestamp` as the raw event. In both findings, `event.start` matches the original Windows XML time when truncated to the displayed milliseconds.

![Finding for record 66431, timestamp approximately 3.258 seconds after original time](../Screenshots/07-timestamp-finding-66431.png)

![Finding for record 66443, timestamp approximately 2.956 seconds before original time](../Screenshots/07-timestamp-finding-66443.png)

*The crops retain the original XML timestamp, record ID, @timestamp and event.start. Personal identity fields in XML continuation lines are masked.*

**Conclusion:** The discrepancy is visible in raw telemetry as well as findings, not solely in finding generation. Four raw timestamps cluster within a fraction of a millisecond despite Windows recording distinct times. This pattern is consistent with shared/batch timestamp assignment, but the exact processing mechanism was not verified. A later clock-alignment check also cannot rule out a historical offset. The negative differences are not literal negative ingestion times; `@timestamp` cannot be treated as a reliable measure of event creation time or ingestion latency here.

The monitor uses `@timestamp` for its rolling ten-minute window. All five records remained comfortably within that window during the test, but such discrepancies could affect membership near its edge. Before production use I would verify timestamp semantics and late-arrival behavior, assess event-time correlation using the original event time, and monitor clock synchronization. No monitor changes were made for this investigation.

## Validation and cleanup

### Windows endpoint

At the end of the initial testing session:

- Wazuh agent service and VirtualBox Guest Additions service running.
- Original local administrator membership verified.
- Temporary `SOC-LAB-*` local users absent.
- Temporary test files removed from `C:\SOC-Lab\FIM`; monitored directory retained.
- Temporary PowerShell test file removed.

### Ubuntu server

After the follow-up timestamp investigation and most successful-logon checks, I checked server health again:

```bash
date -u
systemctl is-active wazuh-manager.service wazuh-indexer.service wazuh-dashboard.service
df -h /
```

At 04:53:17 UTC on January 1, 2027 (11:53:17 PM EST on December 31, 2026), all three services returned `active`. The root filesystem had approximately 73 GB available and 23% utilization.

![Post-investigation Wazuh server health](../Screenshots/00-server-health.png)

### Wazuh dashboard and snapshots

![Windows endpoint active at initial lab completion](../Screenshots/00-agent-active.webp)

Agent 001 was active and connected at the initial completion of testing. Both VMs were shut down cleanly and snapshots were created after that session. These original snapshots were retained during follow-up validation. The original monitor configuration was used to test the four/five-failure boundary; no Windows updates, additional security policy changes, or monitor modifications were introduced during the retest.

## Key Takeaway

Before assuming missing events indicate a collection problem, verify clocks, selected time windows, agent connectivity, native log generation, and telemetry arrival. For incident chronology, compare the original record timestamps and identifiers rather than assuming dashboard document timestamps represent the time of the underlying action.
