# Lab Architecture and Deployment

## Lab Environment

The environment was built on a Windows host using VirtualBox. The server and endpoint communicate through a dedicated internal network named `SOC-Lab`, with static IPv4 addresses in the 10.77.0.0/24 subnet.

```mermaid
flowchart LR
    Internet((Internet)) <--> NAT[VirtualBox NAT]
    subgraph Host[Windows host / VirtualBox]
        NAT <--> Server["Ubuntu Server / SOC-Wazuh-Server<br/>10.77.0.10<br/>Manager · Indexer · Dashboard"]
        Server <-->|SOC-Lab internal network| Endpoint["Windows 10 / SOC-WIN10<br/>10.77.0.20<br/>Wazuh agent 001"]
        Endpoint -->|Windows logs and endpoint telemetry| Server
    end
```

| VM | Operating system | CPU | RAM | Virtual disk |
| --- | --- | ---: | ---: | ---: |
| SOC-Wazuh-Server | Ubuntu Server 24.04 LTS | 4 vCPU | 8 GB | 120 GB |
| SOC-WIN10 | Windows 10 Education 22H2 | 4 vCPU | 6 GB | 50 GB |

| VM | Adapter | Mode | Address / status |
| --- | --- | --- | --- |
| Server | 1 | NAT | Installation and update access |
| Server | 2 | Internal network `SOC-Lab` | 10.77.0.10/24 |
| Endpoint | 1 | NAT | Disconnected during testing |
| Endpoint | 2 | Internal network `SOC-Lab` | 10.77.0.20/24 |

No default gateway was configured on the internal adapters. The Windows endpoint accessed the Wazuh dashboard over the lab network. The server's NAT adapter was used for external downloads.

## Deployment Methodology

1. Install Ubuntu Server and Windows 10 in VirtualBox, configure the internal network, and take baseline snapshots.
2. Install the Wazuh 5.0.0 manager, indexer, and dashboard on Ubuntu using the installation assistant.
3. Confirm the dashboard is accessible at the server's internal IP address. Rotate the initial administrator password.
4. Transfer the dashboard CA certificate and Windows agent installer to the endpoint through the lab's trusted transfer process. Verify file integrity before installation.
5. Install the Wazuh Windows agent and enroll it using the server's enrollment workflow. Do not include enrollment material or passwords in public documentation.
6. Confirm that agent 001, `SOC-WIN10`, is active. Verify service state and generate a test event to prove data is being received.

## Supporting Evidence

![Active agent and endpoint address](../Screenshots/00-agent-active.webp)

*Connected Wazuh 5.0.0 agent reporting from the Windows endpoint.*

![Server health and root filesystem utilization](../Screenshots/00-server-health.png)

*Post-investigation server health check, January 1, 2027 at 04:53:17 UTC (December 31, 2026 at 11:53:17 PM EST): manager, indexer, and dashboard active; 73 GB available and root filesystem 23% utilized.*

## Security Considerations

- Separate lab traffic from the host's physical network.
- Protect administrative credentials, agent enrollment material, and private keys.
- Establish trust in the lab dashboard certificate rather than ignoring certificate warnings.
- Restrict the Windows guest's network access during controlled testing.
- Use snapshots to preserve reproducible states.
- Treat a single-server lab deployment as a learning environment rather than a production architecture.
