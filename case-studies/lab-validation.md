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

Subsequent comparisons were much closer, and the custom monitor successfully evaluated the rolling ten-minute window. The screenshots were captured at different moments, so these comparisons do not establish a precision clock offset or guarantee long-term synchronization.

## Final Validation

### Windows endpoint

- Wazuh agent service and VirtualBox Guest Additions service running.
- Original local administrator membership verified.
- Temporary `SOC-LAB-*` local users absent.
- Temporary files removed from `C:\SOC-Lab\FIM`; monitored directory retained.
- Temporary PowerShell test file removed.

### Ubuntu server

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
df -h /
```

All three services returned `active`. The root filesystem showed approximately 73 GB available and 22% utilization.

![Final Wazuh server health](../Screenshots/00-server-health.png)

### Wazuh dashboard

![Windows endpoint active before shutdown](../Screenshots/00-agent-active.webp)

Agent 001 was active and connected before shutdown.

Both VMs were shut down cleanly and new final snapshots were created after testing. The snapshots preserve the operational lab configuration for future demonstrations and further investigation.

## Follow-up detection validation

At the start of the follow-up session, I confirmed the services were running and checked both systems' clocks. I kept the original monitor configuration and validated the exact four/five-failure boundary. The original VM snapshots were retained. No Windows updates, additional security policy changes, or monitor modifications were introduced during the retest.

The initial seven-event positive test showed roughly a minute of difference between the first/last native-event timestamps and the corresponding first/last finding timestamps. This is an observed timestamp difference, not a measured ingestion latency: prior clock discrepancies and batch processing could contribute, and the individual records were not joined by ID to calculate per-event latency.

## Key Takeaways

Timestamp health is an operational dependency for SIEM correlation. Before assuming missing events indicate a collection problem, confirm system clocks, search time windows, agent connectivity, native log generation, and data arrival. The Wazuh findings and successful correlation test provide end-to-end evidence for the tested workflow.
