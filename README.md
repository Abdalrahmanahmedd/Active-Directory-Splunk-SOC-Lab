# Active Directory & Splunk SOC Home Lab

![Platform](https://img.shields.io/badge/Platform-VirtualBox-blue)
![SIEM](https://img.shields.io/badge/SIEM-Splunk-black)
![Active Directory](https://img.shields.io/badge/Directory-Active%20Directory-blue)
![Project Status](https://img.shields.io/badge/Project-In%20Progress-orange)

## Project Overview

This project focuses on building an on-premises enterprise-style Active Directory environment integrated with Splunk Enterprise to establish a centralized Security Operations Center (SOC) monitoring and investigation environment.

The lab simulates a small corporate network where Windows endpoints and a Domain Controller generate security telemetry that is collected, forwarded, and analyzed centrally using Splunk.

The environment will also be used to perform controlled attack simulations, develop detection capabilities, investigate security events, and document practical SOC workflows.

The project follows a hands-on approach, starting with virtual infrastructure preparation and network configuration before progressing into Active Directory deployment, SIEM integration, attack simulation, and security investigations.

## Quick Access – Project Documentation

| Part | Documentation | Status |
|---|---|---|
| Part 1 | [Lab Environment Preparation](01-Lab-Environment-Preparation/Part-01-Lab-Environment-Preparation.pdf) | Completed |
| Part 2 | [Network Configuration and Splunk Deployment](02-Network-Infrastructure-and-Splunk/Part-02-Network-Configuration-and-Splunk-Deployment.pdf) | Completed |
| Part 3 | Active Directory Implementation | Planned |
| Part 4 | Windows Domain Integration | Planned |
| Part 5 | Splunk SIEM Configuration | Planned |
| Part 6 | Sysmon and Log Forwarding | Planned |
| Part 7 | Attack Simulation | Planned |
| Part 8 | SOC Detection and Investigations | Planned |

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
- Document investigation findings and recommended response actions.

## Lab Architecture

The environment consists of four virtual machines connected through a dedicated VirtualBox NAT Network.

| Machine | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2019 | Active Directory Domain Services and DNS |
| SPLUNK01 | Ubuntu Server 24.04 LTS | Splunk Enterprise SIEM |
| WIN10-01 | Windows 10 Pro | Windows endpoint |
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

*Note: These are the planned lab addresses. Verify the actual configuration during deployment. Once Active Directory DNS is configured, Windows domain members will use the Domain Controller as their DNS server.*

### Logical Architecture

```mermaid
flowchart TB
    subgraph LAB["VirtualBox SOC Lab - 192.168.10.0/24"]
        DC["DC01<br/>Windows Server<br/>Active Directory + DNS<br/>Sysmon + Universal Forwarder"]
        WIN["WIN10-01<br/>Windows 10 Pro<br/>Sysmon + Universal Forwarder<br/>Atomic Red Team"]
        KALI["KALI01<br/>Kali Linux<br/>Attack Simulation"]
        SPLUNK["SPLUNK01<br/>Ubuntu Server<br/>Splunk Enterprise SIEM"]

        DC -->|Telemetry| SPLUNK
        WIN -->|Telemetry| SPLUNK
        KALI -->|Controlled Testing| DC
        KALI -->|Controlled Testing| WIN
    end

    HOST["Windows 11 Host"]
    HOST <-->|Management and Access| SPLUNK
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

### Phase 1 – Lab Environment Preparation

**Status: Completed**

- Installed and configured Oracle VirtualBox.
- Obtained the required operating system installation media.
- Prepared the Windows Server, Windows 10, Kali Linux, and Ubuntu Server virtual machines.
- Configured the initial virtual machine resources.

**Documentation:** [Part 1 – Lab Environment Preparation](01-Lab-Environment-Preparation/Part-01-Lab-Environment-Preparation.pdf)

### Phase 2 – Network Configuration and Splunk Deployment

**Status: Completed**

- Created the VirtualBox NAT Network.
- Configured network connectivity between virtual machines.
- Configured static IP addressing for the lab infrastructure.
- Configured Ubuntu Server and OpenSSH.
- Downloaded and installed Splunk Enterprise.
- Installed Splunk Universal Forwarder on Windows endpoints.
- Deployed Sysmon and configured Windows event collection.
- Configured Splunk receiving on TCP port 9997.
- Created the endpoint index and verified telemetry collection.

**Documentation:** [Part 2 – Network Configuration and Splunk Deployment](02-Network-Infrastructure-and-Splunk/Part-02-Network-Configuration-and-Splunk-Deployment.pdf)

### Phase 3 – Active Directory Implementation

**Status: Planned**

- Install Active Directory Domain Services.
- Promote Windows Server to a Domain Controller.
- Configure the domain and DNS services.
- Create organizational units, users, and groups.
- Configure domain policies and security settings.

### Phase 4 – Windows Domain Integration

**Status: Planned**

- Configure Windows 10 to use the Domain Controller for DNS.
- Join the Windows endpoint to the Active Directory domain.
- Verify domain authentication and connectivity.
- Validate domain-related security event generation.

### Phase 5 – Splunk SIEM Configuration

**Status: Planned**

- Configure Splunk indexes and data sources.
- Organize incoming endpoint telemetry.
- Develop SPL searches for security monitoring.
- Create dashboards and visualizations.
- Validate event collection from domain systems.

### Phase 6 – Sysmon and Log Forwarding

**Status: Planned**

- Fine-tune Sysmon configurations.
- Configure additional Windows event channels.
- Validate telemetry coverage across domain systems.
- Troubleshoot and optimize log forwarding.

### Phase 7 – Attack Simulation

**Status: Planned**

- Perform controlled attack simulations using Kali Linux.
- Execute Atomic Red Team tests on the Windows endpoint.
- Generate security-relevant events.
- Observe the resulting telemetry in Splunk.
- Document attack scenarios and expected event evidence.

### Phase 8 – SOC Detection and Investigations

**Status: Planned**

- Develop detection searches using SPL.
- Investigate suspicious endpoint and domain activity.
- Analyze event timelines and identify indicators of compromise.
- Build security monitoring dashboards.
- Document investigation findings and recommended response actions.

## Repository Structure

```text
Active-Directory-Splunk-SOC-Lab/
│
├── README.md
│
├── 01-Lab-Environment-Preparation/
│   ├── Part-01-Lab-Environment-Preparation.pdf
│   └── Screenshots/
│
├── 02-Network-Infrastructure-and-Splunk/
│   ├── Part-02-Network-Configuration-and-Splunk-Deployment.pdf
│   └── Screenshots/
│
├── 03-Active-Directory-Implementation/
├── 04-Windows-Domain-Integration/
├── 05-Splunk-SIEM-Configuration/
├── 06-Sysmon-and-Log-Forwarding/
├── 07-Attack-Simulation/
├── 08-SOC-Detection-and-Investigations/
│
└── 09-Resources/
    └── References.md
```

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

## Security Disclaimer

This environment is intended strictly for educational purposes and authorized security testing.

All attack simulations will be performed within the isolated virtual lab environment. No testing will be conducted against systems or networks without explicit authorization.

## Author

**Abdelrahman Ahmed**

Cybersecurity | SOC Analysis | SIEM | Active Directory

- [LinkedIn](https://linkedin.com/in/abdalrahmanahmed54)
- [GitHub](https://github.com/Abdalrahmanahmedd)

---

*This project is continuously evolving as new components, detections, attack simulations, and investigation scenarios are implemented.*
