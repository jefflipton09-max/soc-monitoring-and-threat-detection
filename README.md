# SOC Monitoring and Threat Detection Using Wazuh

## Project Overview

This project demonstrates how a security operations center (SOC) analyst can collect endpoint telemetry, investigate security findings, assess system exposure, and develop a threshold-based detection using a self-contained virtual lab.

I deployed a Wazuh server on Ubuntu and enrolled a Windows 10 endpoint. I generated controlled Windows security events, investigated their corresponding telemetry in Wazuh, assessed vulnerabilities and baseline configurations, and validated a custom monitor against both below-threshold and above-threshold activity.

The purpose was to understand the complete defensive monitoring workflow: generating evidence, locating it, interpreting it in context, tuning detection logic, and validating the result.

**Project status:** Lab implementation and testing completed; final VM snapshots created.

## Objectives

- Deploy and verify a centralized SIEM and endpoint agent in an isolated lab.
- Investigate authentication failures and Windows process creation.
- Collect PowerShell script block logs and identify suspicious execution patterns.
- Monitor file creation, modification, and deletion with file integrity monitoring.
- Track local account creation, privileged group membership changes, and account removal.
- Assess vulnerabilities and validate security configuration changes.
- Develop, test, and document a custom repeated-logon-failure detection.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| VirtualBox | Virtualization and isolated internal networking |
| Ubuntu Server 24.04 LTS | Wazuh server, indexer, and dashboard |
| Windows 10 Education 22H2 | Monitored endpoint and controlled event generation |
| Wazuh 5.0.0 | Endpoint telemetry, findings, FIM, vulnerability detection, and configuration assessment |
| OpenSearch Alerting | Custom bucket-level correlation monitor |
| PowerShell, Windows Event Viewer, Group Policy | Event generation, native verification, and endpoint configuration |

## Lab Environment

| System | Role | Internal IP |
| --- | --- | --- |
| SOC-Wazuh-Server | Wazuh manager, indexer, dashboard | 10.77.0.10 |
| SOC-WIN10 | Windows endpoint; agent ID 001 | 10.77.0.20 |

Both VMs share an isolated VirtualBox internal network. The Ubuntu server also has a NAT adapter for installation and updates. The Windows endpoint's NAT connection was disconnected during testing.

See [Lab Architecture and Deployment](architecture/README.md) for the topology, VM configuration, and validation process.

![Wazuh agent summary showing the connected Windows endpoint](Screenshots/00-agent-active.webp)

*Figure 1. Wazuh agent 001 is active and reporting from SOC-WIN10.*

## Methodology

1. Configure the lab, deploy the Wazuh components, and enroll the endpoint.
2. Generate controlled activity and verify the underlying Windows events where applicable.
3. Locate telemetry and findings using event IDs, unique test markers, or monitored file names.
4. Examine event context, severity, and MITRE ATT&CK mappings without treating a mapping as proof of an attack.
5. Validate selected configuration changes and build a custom correlation monitor.
6. Confirm the detection's behavior against positive and negative test cases, remove temporary artifacts, verify system health, and take final snapshots.

## Investigations

| Case study | Objective | Observed result |
| --- | --- | --- |
| [01 — Failed authentication](case-studies/01-failed-authentication.md) | Detect a controlled failed sign-in | Windows event 4625 produced a low-severity finding |
| [02 — Process creation](case-studies/02-process-creation.md) | Confirm command-line visibility | Two matching event 4688 records in raw telemetry |
| [03 — PowerShell monitoring](case-studies/03-powershell-monitoring.md) | Collect script blocks and detect a suspicious execution pattern | High-severity finding for executing downloaded text as code |
| [04 — File integrity monitoring](case-studies/04-file-integrity-monitoring.md) | Monitor a file's lifecycle | Creation, modification, and deletion findings; hash change verified |
| [05 — Account and group monitoring](case-studies/05-account-monitoring.md) | Track local identity and privilege changes | Four findings covering the temporary account lifecycle |
| [06 — Vulnerability and configuration assessment](case-studies/06-vulnerability-configuration.md) | Identify exposure and verify remediation | 3,644 reported vulnerability records; two CIS checks changed to passed |
| [07 — Custom correlation detection](case-studies/07-logon-correlation.md) | Identify repeated logon failures | Three findings produced no alert; seven matching findings produced one active severity-2 alert |

## Key Findings

### Detection and correlation

Individual logon failures appeared as low-severity findings. A custom monitor correlated those findings by source IP, endpoint, and target username, evaluating a rolling ten-minute window every minute. When the matching count reached five, the monitor generated a higher-priority alert.

| Validation | Matching findings | Observed monitor result |
| --- | ---: | --- |
| Below threshold | 3 | 0 active alerts |
| Above threshold | 7 | 1 active alert, severity 2 |

![Custom correlation monitor showing one active alert](Screenshots/07-active-alert.webp)

*Figure 2. The custom monitor triggered during the controlled positive test.*

### Vulnerability assessment and endpoint hardening

Wazuh reported 3,644 vulnerability records, including 104 classified as critical. This was a scanner inventory, not evidence of exploitation. I inspected a critical finding, identified the installed and reported fixed OS builds, and documented recommended patch validation.

I also configured a Windows interactive logon notice and verified that both associated CIS checks changed from failed to passed.

| Configuration assessment metric | Before | After |
| --- | ---: | ---: |
| Passed | 118 | 120 |
| Failed | 301 | 299 |
| Not applicable | 5 | 5 |
| Score | 28.162% | 28.64% |

The score improved by approximately 0.478 percentage points. This was a limited hardening exercise, not a complete CIS implementation or a patching exercise.

## Troubleshooting and Validation

Reliable timestamp alignment was essential to the investigations. The Windows guest clock lagged behind the server and caused recent findings to fall outside the dashboard's selected time window. I investigated the guest time source, installed VirtualBox Guest Additions, and rechecked UTC time and event visibility.

See [Lab Validation and Troubleshooting](case-studies/lab-validation.md) for the issue, corrective actions, and final cleanup.

## Key Takeaways

- Raw telemetry and security findings serve different purposes; an ingested event does not necessarily generate a finding.
- Event IDs, timestamps, usernames, hostnames, and process details provide context for triage.
- Aggregating repeated low-severity findings can surface patterns that warrant investigation.
- A detection should be tested against activity below and above its threshold.
- Security configuration remediation should be verified through a subsequent assessment, not assumed from a successful command.
- Time synchronization is foundational to reliable SIEM searches and correlation.

## Limitations and Scope

The lab uses one controlled Windows endpoint and simulated, benign activity. No real compromise, network-based brute-force attack, external payload transfer, vulnerability exploitation, or production deployment was performed. The vulnerability records reflect the assessment at the time of testing. Patching and comprehensive CIS hardening were outside this exercise. ATT&CK labels describe the rules' mappings, not proof of adversary behavior.

The exported [custom monitor definition](detection/repeated-windows-logon-failures.json) is included as a reference with instance-specific metadata removed. The original monitor was tested in the lab; importing this edited reference was not separately tested.

All screenshots are selected from the lab sessions. Screens containing unnecessary personal identifiers, credentials, or enrollment information are excluded.

## References

- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Wazuh detection workflow](https://documentation.wazuh.com/current/user-manual/data-analysis/detection-workflow.html)
- [OpenSearch Alerting triggers](https://docs.opensearch.org/latest/observing-your-data/alerting/triggers/)
- [Microsoft Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings)
- [MITRE ATT&CK](https://attack.mitre.org/)
