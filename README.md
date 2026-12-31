# Active Directory & Splunk SOC Home Lab

![Platform](https://img.shields.io/badge/Platform-VirtualBox-blue)
![SIEM](https://img.shields.io/badge/SIEM-Splunk-000000)
![Directory Services](https://img.shields.io/badge/Directory%20Services-Active%20Directory-blue)
![Status](https://img.shields.io/badge/Project-In%20Progress-orange)

## Project Overview

This project focuses on building an on-premises enterprise-style Active Directory environment integrated with Splunk Enterprise to establish a centralized Security Operations Center (SOC) monitoring and investigation environment.

The lab is designed to simulate a small corporate network where Windows endpoints and a Domain Controller generate security telemetry that is collected, forwarded, and analyzed centrally using Splunk.

The environment will also be used to perform controlled attack simulations, develop detection capabilities, investigate security events, and document practical SOC workflows.

The project follows a hands-on approach, starting with virtual infrastructure preparation and network configuration before progressing into Active Directory deployment, SIEM integration, attack simulation, and security investigations.

## Project Objectives

- Build an enterprise-style virtual network using Oracle VirtualBox.
- Deploy and configure an on-premises Active Directory Domain Controller.
- Integrate Windows endpoints into the domain environment.
- Deploy Splunk Enterprise as the centralized SIEM platform.
- Configure Splunk Universal Forwarder to collect and forward endpoint telemetry.
- Deploy Sysmon to capture detailed Windows system activity.
- Centralize and analyze Windows security events.
- Perform controlled attack simulations using Kali Linux and Atomic Red Team.
- Develop and test security detection logic using Search Processing Language (SPL).
- Create dashboards and investigate security alerts.
- Document investigation findings and technical procedures.

## Lab Architecture

The environment consists of four virtual machines connected through a dedicated VirtualBox NAT Network.

| Machine | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2019 | Active Directory Domain Services and DNS |
| SPLUNK01 | Ubuntu Server 24.04 LTS | Splunk Enterprise SIEM |
| WIN10-01 | Windows 10 Pro | Domain-joined endpoint |
| KALI01 | Kali Linux | Attack simulation machine |

### Network Configuration

The virtual machines communicate through a dedicated VirtualBox NAT Network.

| Component | IP Address |
|---|---|
| NAT Network | 192.168.10.0/24 |
| SPLUNK01 | 192.168.10.10 |
| DC01 | 192.168.10.20 |
| WIN10-01 | 192.168.10.30 |
| KALI01 | 192.168.10.40 |

*Note: These are the planned static addresses for the lab. The actual configuration should be verified during deployment. Windows domain members will use the Domain Controller as their DNS server after Active Directory DNS is configured.*

### Logical Architecture

```mermaid
flowchart TB
    subgraph LAB["VirtualBox SOC Lab - 192.168.10.0/24"]
        DC["DC01<br/>Windows Server<br/>Active Directory + DNS<br/>Sysmon + Universal Forwarder"]
        WIN["WIN10-01<br/>Windows 10 Pro<br/>Sysmon + Universal Forwarder<br/>Atomic Red Team"]
        KALI["KALI01<br/>Kali Linux<br/>Attack Simulation"]
        SPLUNK["SPLUNK01<br/>Ubuntu Server<br/>Splunk Enterprise SIEM"]
        
        DC -->|Forward telemetry| SPLUNK
        WIN -->|Forward telemetry| SPLUNK
        KALI -->|Controlled testing| DC
        KALI -->|Controlled testing| WIN
    end

    HOST["Windows 11 Host"]
    HOST <-->|Lab management and access| SPLUNK
```

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization platform |
| Windows Server 2019 | Active Directory Domain Controller |
| Windows 10 Pro | Windows endpoint |
| Ubuntu Server 24.04 LTS | Splunk server operating system |
| Splunk Enterprise | SIEM and centralized log analysis |
| Splunk Universal Forwarder | Endpoint log forwarding |
| Sysmon | Detailed Windows system monitoring |
| Kali Linux | Security testing and attack simulation |
| Atomic Red Team | Controlled adversary emulation |
| PowerShell | Windows administration and testing |
| Linux / Bash | Linux administration and configuration |
| SPL | Security event searching and analysis |

## Project Implementation Phases

The project is divided into the following implementation phases.

### Phase 1 – Lab Environment Preparation

- Install and configure Oracle VirtualBox.
- Obtain the required operating system installation media.
- Prepare the Windows Server, Windows 10, Kali Linux, and Ubuntu Server virtual machines.
- Configure the initial virtual machine resources.

<badge color="success">Completed</badge>

### Phase 2 – Network Configuration and Splunk Deployment

- Create the VirtualBox NAT Network.
- Configure network connectivity between virtual machines.
- Assign static IP addresses to the lab infrastructure.
- Configure Ubuntu Server and OpenSSH.
- Download and install Splunk Enterprise.
- Configure Splunk Universal Forwarder on Windows endpoints.
- Deploy Sysmon and configure Windows event collection.
- Configure Splunk receiving and endpoint indexing.
- Verify centralized telemetry collection.

<badge color="warning">In Progress</badge>

### Phase 3 – Active Directory Implementation

- Install Active Directory Domain Services.
- Promote Windows Server to a Domain Controller.
- Configure the domain and DNS services.
- Create organizational units, users, and groups.
- Configure domain policies and security settings.

<badge>Planned</badge>

### Phase 4 – Windows Domain Integration

- Configure Windows 10 to use the Domain Controller for DNS.
- Join the Windows endpoint to the Active Directory domain.
- Verify domain authentication and connectivity.
- Validate domain-related security event generation.

<badge>Planned</badge>

### Phase 5 – Splunk SIEM Configuration

- Configure Splunk indexes and data sources.
- Organize incoming endpoint telemetry.
- Develop SPL searches for security monitoring.
- Create dashboards and visualizations.
- Validate event collection from the Domain Controller and endpoint.

<badge>Planned</badge>

### Phase 6 – Sysmon and Log Forwarding

- Fine-tune Sysmon configurations.
- Configure additional Windows event channels.
- Validate telemetry coverage across domain systems.
- Troubleshoot and optimize log forwarding.

<badge>Planned</badge>

### Phase 7 – Attack Simulation

- Perform controlled attack simulations using Kali Linux.
- Execute Atomic Red Team tests on the Windows endpoint.
- Generate security-relevant events.
- Observe the resulting telemetry in Splunk.
- Document attack scenarios and expected event evidence.

<badge>Planned</badge>

### Phase 8 – SOC Detection and Investigations

- Develop detection searches using SPL.
- Investigate suspicious endpoint and domain activity.
- Analyze event timelines and identify indicators of compromise.
- Build security monitoring dashboards.
- Document investigation findings and recommended response actions.

<badge>Planned</badge>

## Repository Structure

```text
Active-Directory-Splunk-SOC-Lab/
│
├── README.md
├── 01-Lab-Environment-Preparation/
├── 02-Network-Infrastructure-and-Splunk/
├── 03-Active-Directory-Implementation/
├── 04-Windows-Domain-Integration/
├── 05-Splunk-SIEM-Configuration/
├── 06-Sysmon-and-Log-Forwarding/
├── 07-Attack-Simulation/
├── 08-SOC-Detection-and-Investigations/
└── 09-Resources/
```

Each implementation phase will contain its own documentation, screenshots, configuration files, and investigation material where applicable.

## Learning Outcomes

Through this project, I aim to develop practical experience in:

- Windows Server administration and Active Directory management.
- Enterprise network configuration and troubleshooting.
- SIEM deployment and centralized log management.
- Windows event logging and endpoint monitoring.
- Security telemetry collection and analysis.
- Detection engineering and SPL development.
- Adversary emulation and attack simulation.
- SOC alert triage and investigation methodology.
- Technical documentation and incident reporting.

## Security and Lab Disclaimer

This environment is intended strictly for educational purposes and authorized security testing.

All attack simulations will be performed within the isolated virtual lab environment. No testing will be conducted against systems or networks without explicit authorization.

## Author

**Abdelrahman Ahmed**

Cybersecurity | SOC Analysis | SIEM | Active Directory

- [LinkedIn](https://linkedin.com/in/abdalrahmanahmed54)
- [GitHub](https://github.com/Abdalrahmanahmedd)

---

*This project is continuously evolving as new components, detections, attack simulations, and investigation scenarios are implemented.*
