# SOC Home Lab — Detection & Incident Analysis

A hands-on SOC lab built to simulate attack scenarios, collect endpoint telemetry, and investigate security events using Wazuh, Sysmon, Kali Linux, and Windows 10.

> **Disclaimer:** all simulations were performed against systems I own, inside an isolated internal network (`SOC-LAB`).

## 1. Lab Architecture

### Environment

| Component | Role | IP Address | OS / Version |
|---|---|---|---|
| Kali Linux | Attacker | 192.168.100.40 | Kali Linux |
| Windows 10 | Target Endpoint (Sysmon + Wazuh Agent) | 192.168.100.30 | Windows 10 Home (build 19045) |
| Ubuntu Server | Wazuh SIEM (Manager, Indexer, Dashboard) | 192.168.100.10 | Ubuntu Server 26.04 LTS |

- **Host:** HP EliteDesk, 32 GB RAM
- **Virtualization:** Oracle VirtualBox
- **Network:** Internal Network `SOC-LAB`, subnet `192.168.100.0/24`
- **SIEM:** Wazuh 5.0.0 (all-in-one installation)
- **Endpoint telemetry:** Sysmon v15.31 with the SwiftOnSecurity configuration

![Lab Architecture](screenshots/01-infrastructure/lab-architecture.png)

## 2. Lab Setup

### Network Configuration

All VMs communicate through a VirtualBox Internal Network named `SOC-LAB`.

| VM | Network | IP Address |
|---|---|---|
| Kali Linux | Internal Network `SOC-LAB` | 192.168.100.40 |
| Windows 10 | Internal Network `SOC-LAB` | 192.168.100.30 |
| Ubuntu Server | NAT (internet access) + Internal Network `SOC-LAB` | 192.168.100.10 |

The Wazuh Dashboard is reached from the host through a VirtualBox NAT port forwarding rule (`127.0.0.1:8443` → `10.0.2.15:443`), at `https://127.0.0.1:8443` (self-signed certificate).

![VirtualBox port forwarding rule for the Wazuh Dashboard](screenshots/01-infrastructure/virtualbox-port-forwarding.png)

### SIEM Configuration

- Ubuntu Server running Wazuh (Indexer, Manager and Dashboard installed on the same host).

![Wazuh installation finished on Ubuntu Server](screenshots/02-siem/wazuh-install-complete.png)

- Wazuh Dashboard accessible from the host (screenshot taken before the agent was enrolled).

![Wazuh Dashboard overview](screenshots/02-siem/wazuh-dashboard.png)

### Windows Endpoint Configuration

- Installed and registered the Wazuh Agent (agent `001`, `WIN10-ENDPOINT`, status active).

![Wazuh agent registered and active](screenshots/04-windows-endpoint/wazuh-agent-registered.png)

- Installed Sysmon and configured it with the SwiftOnSecurity configuration (`Sysmon64` service running).

![Sysmon installed and running](screenshots/04-windows-endpoint/sysmon-installed.png)

- Enabled collection of Windows Security and Sysmon Operational events. Sysmon events from the endpoint are searchable in Wazuh Discover.

<!-- TODO: add a screenshot of the agent ossec.conf <localfile> entries for Security and Sysmon/Operational -->

![Sysmon event received in Wazuh Discover](screenshots/05-detection/sysmon-event-3-network-connection.png)

## 3. Attack Simulations & Investigations

The following exercises were performed in the isolated lab environment. Each report documents the objective, simulation, findings, and supporting evidence.

| Exercise | MITRE ATT&CK | Description | Report |
|---|---|---|---|
| Network Service Discovery | T1046 | Nmap scanning and service discovery | [View Report](documentation/network-scan-mitre-t1046.md) |
| SMB Share Discovery Attempt | T1135 | SMB enumeration blocked by firewall | [View Report](documentation/smb-discovery-mitre-t1135.md) |
| SSH Password Guessing | T1110.001 | Controlled SSH authentication attempts | [View Report](documentation/brute-force-mitre-t1110.md) |
| PowerShell Execution Analysis | T1059.001 | PowerShell process telemetry analysis | [View Report](documentation/powershell-execution-mitre-t1059.001.md) |

## 4. Detection Evidence

**Sysmon Event ID 3 (network connection):** inbound TCP connection from the Kali machine (`192.168.100.40`) to the Windows endpoint (`192.168.100.30`) on port 8080, captured in Wazuh.

![Sysmon Event ID 3 in Wazuh](screenshots/05-detection/sysmon-event-3-network-connection.png)

**Sysmon Event ID 1 (process creation):** `whoami.exe /all` launched from `powershell.exe` on the endpoint, mapped to MITRE ATT&CK T1033 (System Owner/User Discovery) and T1069 (Permission Groups Discovery).

![Sysmon Event ID 1 whoami /all](screenshots/05-detection/t1033-t1069-whoami-sysmon-event-1.png)

## 5. Repository Structure

```text
SOC-Home-Lab/
├── README.md
├── documentation/
│   ├── network-scan-mitre-t1046.md
│   ├── smb-discovery-mitre-t1135.md
│   ├── brute-force-mitre-t1110.md
│   └── powershell-execution-mitre-t1059.001.md
├── screenshots/
│   ├── 01-infrastructure/
│   ├── 02-siem/
│   ├── 04-windows-endpoint/
│   └── 05-detection/
└── configs/
```

## 6. Skills Demonstrated

- SIEM monitoring and event investigation
- Log search and filtering in Wazuh Discover
- Windows Security Event Analysis
- Sysmon telemetry analysis
- Network scanning and service discovery
- SSH authentication investigation
- MITRE ATT&CK mapping
- VirtualBox networking (Internal Network, NAT, port forwarding)
- Linux and Windows administration

## 7. Tools & Technologies

- Wazuh 5.0.0
- Sysmon (SwiftOnSecurity configuration)
- Kali Linux
- Windows 10
- Ubuntu Server
- Oracle VirtualBox
- Nmap
- Hydra
- MITRE ATT&CK
