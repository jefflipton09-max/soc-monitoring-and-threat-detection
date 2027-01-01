# SOC Monitoring and Threat Detection Using Wazuh

## Project Overview

This project demonstrates how a security operations center (SOC) analyst can collect endpoint telemetry, investigate security findings, assess system exposure, and develop a threshold-based detection using a self-contained virtual lab.

I deployed a Wazuh server on Ubuntu and enrolled a Windows 10 endpoint. I generated controlled Windows security events, investigated their corresponding telemetry in Wazuh, assessed vulnerabilities and baseline configurations, and validated a custom monitor against both below-threshold and above-threshold activity.

The purpose was to understand the complete defensive monitoring workflow: generating evidence, locating it, interpreting it in context, tuning detection logic, and validating the result.

**Project status:** Lab implementation completed; original VM snapshots preserved and detection boundary retested.

## Featured Result — Detection Engineering

I built a per-bucket monitor that evaluates Windows failed-logon findings every minute. It alerts when at least five findings share the same source IP, endpoint, and target username within ten minutes.

| Controlled test | Matching findings | Observed result |
| --- | ---: | --- |
| Original negative test | 3 | No active alert |
| Boundary negative test | 4 | No active alert |
| Boundary positive test | 5 | One active alert, severity 2 |
| Original positive test | 7 | One active alert, severity 2 |

![Active alert generated at the five-failure boundary](Screenshots/07-boundary-five-alert.png)

*The monitor triggered at 11:13 PM EST on December 31, 2026. [Full monitor view](Screenshots/07-boundary-five-monitor.webp).*

![Extraction query confirms five failures for the same target user, endpoint, and loopback source](Screenshots/07-boundary-five-bucket.png)

*The read-only query preview independently confirms five matching findings for SOC-LAB-CORR-FIVE, SOC-WIN10, and source ::1. The monitor's alert row did not display the bucket itself.*

**[View detection design and validation](case-studies/07-logon-correlation.md) · [Read the SOC triage report](case-studies/triage-report.md) · [Inspect the monitor JSON](detection/repeated-windows-logon-failures.json)**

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

The [agent enrollment and server health evidence](architecture/README.md#supporting-evidence) is included in the architecture document. Windows 10 Education 22H2 was retained as an isolated lab endpoint; its standard support ended October 14, 2025. See the [vulnerability assessment](case-studies/06-vulnerability-configuration.md) for the implications.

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
| [07 — Custom correlation detection](case-studies/07-logon-correlation.md) | Identify repeated logon failures | Four findings produced no alert; five matching findings produced one active severity-2 alert |

## Key Findings

### Vulnerability assessment and endpoint hardening

Wazuh reported 3,644 vulnerability records, including 104 classified as critical. This was a scanner inventory, not evidence of exploitation. I inspected a critical finding, identified the installed and reported fixed OS builds, and documented recommended patch validation.

I also configured a Windows interactive logon notice and verified that both associated CIS checks changed from failed to passed.

| Configuration assessment metric | Before | After |
| --- | ---: | ---: |
| Passed | 118 | 120 |
| Failed | 301 | 299 |
| Not applicable | 5 | 5 |
| Score | 28.162% | 28.64% |

The score improved by approximately 0.478 percentage points. The account lockout threshold and duration checks remained failed; see the [remediation discussion](case-studies/06-vulnerability-configuration.md#remaining-account-lockout-controls). No vulnerabilities were patched during this limited hardening exercise.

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

Screenshots come from the lab sessions. Selected images are cropped to highlight evidence, and personal identifiers are excluded or masked. Full views are linked where useful. No screenshots have been synthetically reconstructed.

## References

- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Wazuh detection workflow](https://documentation.wazuh.com/current/user-manual/data-analysis/detection-workflow.html)
- [OpenSearch Alerting triggers](https://docs.opensearch.org/latest/observing-your-data/alerting/triggers/)
- [Microsoft Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Microsoft Windows 10 Enterprise and Education lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-enterprise-and-education)
- [Microsoft Windows 10 release information and ESU](https://learn.microsoft.com/en-us/windows/release-health/release-information)
