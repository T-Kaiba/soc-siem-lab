# SIEM Home Lab using Splunk Enterprise

## Project Overview

This project demonstrates the deployment and configuration of a Security Information and Event Management (SIEM) solution using Splunk Enterprise in a virtualized home lab environment.

The lab was built to simulate a small enterprise network consisting of Windows and Linux systems, allowing for centralized log collection, event monitoring, security investigations, and basic attack simulation.

Through this project, I gained hands-on experience with:

* SIEM deployment and administration
* Windows Event Log collection
* Log forwarding using Splunk Universal Forwarder
* Security event investigation using SPL (Search Processing Language)
* Virtual networking and system administration
* Security monitoring and basic threat detection

---

# Lab Architecture

The lab consists of three virtual machines running within VirtualBox.

| Machine       | Operating System | Purpose                |
| ------------- | ---------------- | ---------------------- |
| Kali Linux    | Kali Linux       | Attack Simulation      |
| Ubuntu Server | Ubuntu Server    | Splunk Enterprise SIEM |
| Windows 10    | Windows 10       | Log Source Endpoint    |

## Architecture Diagram

<img width="572" height="372" alt="Architecture (1)" src="https://github.com/user-attachments/assets/f065c4da-a3e6-4a98-8622-ca5fd6832c05" />

---

# Technologies Used

## Virtualization

* VirtualBox

## Operating Systems

* Ubuntu Server
* Windows 10
* Kali Linux

## SIEM Platform

* Splunk Enterprise

## Log Collection

* Splunk Universal Forwarder

## Security Tools

* Nmap
* Windows Event Viewer

---

# Network Configuration

All virtual machines were connected through a VirtualBox NAT Network to allow communication between systems.

| Hostname      | IP Address  | Role              |
| ------------- | ----------- | ----------------- |
| Ubuntu Server | 10.0.2.6    | Splunk Server     |
| Windows 10    | 10.0.2.15   | Log Source        |
| Kali Linux    | 10.0.2.5    | Attack Simulation |

## Network Connectivity Verification

The following tests were performed:

* Ping tests between VMs
* Splunk Web UI accessibility
* Universal Forwarder connectivity validation
* Log forwarding verification

<img width="1013" height="788" alt="ping tests" src="https://github.com/user-attachments/assets/bea4b47d-6341-47e7-8fbb-fa58a129b6e7" />

---

# Splunk Installation

Splunk Enterprise was installed on Ubuntu Server.

## Installation Steps

1. Download Splunk Enterprise package
2. Install package using dpkg
3. Start Splunk service
4. Configure management account
5. Enable boot-start
6. Configure receiving port

## Splunk Web Interface

Splunk Web was accessed through:

```text
http://192.168.56.101:8000
```
on host machine.

OR through:

```text
http://10.0.2.6:8000
```
on any of the Virtual Machines.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/8fc0bd3e-2ec3-4811-8283-6506c4feae90" />

---

# Universal Forwarder Configuration

Splunk Universal Forwarder was installed on the Windows 10 virtual machine.

## Forwarder Configuration

Forwarding Destination:

```text
Server IP: 10.0.2.6
Port: 9997
```

Windows Event Logs monitored:

* Security
* System
* Application

<img width="1153" height="798" alt="image" src="https://github.com/user-attachments/assets/39c3fd1c-535a-4ae6-b227-676b5d14c222" />


---

# Splunk Receiving Configuration

The Splunk server was configured to receive forwarded events on port:

```text
9997
```

Configuration Path:

```text
Settings → Forwarding and Receiving → Configure Receiving
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/127343bf-2327-4f13-9329-3c2025863785" />

---

# Log Collection Verification

After configuring the Universal Forwarder, Windows Event Logs were successfully received and indexed by Splunk.

Sample searches performed:

## All Events

```spl
index=*
```

## Successful Logons

```spl
EventCode=4624
```

## Failed Logons

```spl
EventCode=4625
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/cb598ffe-5fbf-493b-b08d-96ad8d44e273" />

---

# Security Event Analysis

## Successful Logon Events

Windows Security Event:

```text
4624
```

Purpose:

* Track successful authentication activity
* Identify user logins

Sample Search:

```spl
EventCode=4624
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/24cdf2a7-ddc4-489a-8c4c-f9920e1c0684" />

---

## Failed Logon Events

Windows Security Event:

```text
4625
```

Purpose:

* Detect failed authentication attempts
* Identify potential brute-force activity

Sample Search:

```spl
EventCode=4625
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/d405ca04-00e9-445c-8846-45f33bc18b7d" />

---

# Dashboard Creation

Basic dashboards were created to visualize security events.

## Dashboard Panels

### Successful Logins

```spl
EventCode=4624
| stats count
```

### Failed Logins

```spl
EventCode=4625
| stats count
```

### Events by Host

```spl
index=*
| stats count by host
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/620c16cd-a220-4987-b9da-51a72bb01640" />


---

# Attack Simulation

To emulate attacker behavior and generate security-relevant events, Kali Linux was used as an attack simulation workstation.

## Reconnaissance Activity

Nmap scans were executed against lab systems.

Example:

```bash
nmap -sV <target-ip>
```

Purpose:

* Service discovery
* Port enumeration
* Network reconnaissance

<img width="1012" height="788" alt="nmap" src="https://github.com/user-attachments/assets/881eaea3-be88-4636-b398-3e3e15a29f2a" />

---

## Authentication Failure Simulation

Multiple failed login attempts were generated on the Windows system.

Observed Event:

```text
Event ID 4625
```

Detection Query:

```spl
EventCode=4625
```

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/f3dedf49-506d-4c97-a129-9c7b752ec717" />


---

# Challenges and Troubleshooting

During implementation, several issues were encountered and resolved:

## Windows VM Not Responding to Ping

Issue:

* ICMP traffic blocked by Windows Defender Firewall

Resolution:

* Enabled ICMP Echo Request rule

---

## Splunk Installation Failure

Issue:

```text
No space left on device
```

Resolution:

* Increased Ubuntu VM storage capacity
* Expanded filesystem

---

## Splunk Web UI Accessibility

Issue:

* Splunk accessible from VMs but not host machine

Resolution:

* Added Host-Only Network Adapter
* Accessed Splunk through Host-Only IP address

---

## Log Forwarding Troubleshooting

Issue:

* Windows logs not initially appearing in Splunk

Resolution:

* Configured inputs.conf
* Verified Universal Forwarder service
* Confirmed receiving port configuration

---

# Key Skills Demonstrated

* Security Information and Event Management (SIEM)
* Splunk Enterprise Administration
* Windows Event Log Analysis
* Log Forwarding and Collection
* SPL Query Development
* Security Monitoring
* Threat Detection
* Network Troubleshooting
* Virtualization
* Linux Administration
* Windows Administration

---

# Lessons Learned

This project provided practical experience with how Security Operations Centers collect, centralize, and analyze logs from multiple systems.

Key takeaways include:

* Understanding SIEM architecture
* Configuring centralized log collection
* Investigating authentication events
* Creating security monitoring dashboards
* Simulating attacker activity in a controlled environment
* Troubleshooting real-world deployment issues

---

# Future Improvements

Planned enhancements for this lab include:

* Sysmon integration
* Wazuh deployment
* Active Directory environment
* Custom Splunk alerts
* Detection engineering use cases
* Additional Windows and Linux endpoints

---

# Author

Talha Majeed Khan

Cybersecurity | Security Operations | SIEM | Threat Detection

LinkedIn: https://www.linkedin.com/in/talha-majeed-khan/

GitHub: https://github.com/T-Kaiba/
