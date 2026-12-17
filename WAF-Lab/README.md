# Web Application Firewall (WAF) Lab
## NGINX | ModSecurity | OWASP Core Rule Set | Palo Alto | HAProxy

## 1. Project Overview

This lab demonstrates the deployment and integration of an on-premises Web Application Firewall (WAF) using NGINX, ModSecurity v3 and the OWASP Core Rule Set (CRS).

The objective is to understand how Web Application Firewalls protect web applications against common application-layer attacks, inspect HTTP traffic, detect malicious requests and enforce security policies.

The lab extends an existing enterprise network security and application delivery environment built using PNETLab and VMware.

It combines network perimeter security, application delivery, reverse proxy technology and web application security into one integrated architecture.

## 2. Lab Architecture

**Traffic Flow:**

Windows Client → Palo Alto VM-Series Firewall → NGINX + ModSecurity WAF → HAProxy Load Balancer → IIS Web Servers

### Network Components

| Component | IP Address | Function |
|---|---|---|
| Windows Client | 192.168.20.10 | Client accessing web applications |
| Palo Alto Firewall | 192.168.20.1 / 192.168.30.1 | Network perimeter security |
| NGINX WAF Frontend | 192.168.30.10 | Receives and inspects HTTP traffic |
| NGINX WAF Backend | 192.168.10.101 | Application-side connectivity |
| HAProxy | 192.168.10.100 | Application load balancing |
| IIS WEB1 | 192.168.10.11 | Backend web server |
| IIS WEB2 | 192.168.10.12 | Backend web server |

### WAF Network Interfaces

The Ubuntu WAF VM uses three network interfaces:

- ens3 – Backend application network.
- ens4 – Frontend network connected to the Palo Alto firewall.
- ens5 – Management network.

## 3. Technologies Used

| Technology | Version / Platform | Purpose |
|---|---|---|
| Ubuntu Server | 22.04 LTS | WAF operating system |
| NGINX | 1.18.0 | Reverse proxy |
| ModSecurity | 3.0.6 | Web Application Firewall engine |
| ModSecurity NGINX Connector | 1.0.4 | NGINX integration |
| OWASP CRS | 3.3.2 | Web attack detection rules |
| Palo Alto VM-Series | PAN-OS 11.2.5 | Network firewall |
| HAProxy | 2.4.30 | Application delivery and load balancing |
| Microsoft IIS | Windows Server | Backend web applications |
| PNETLab | Virtual lab environment | Network simulation |
| VMware Workstation | Virtualisation platform | Infrastructure hosting |

## 4. Implementation Stages

### Stage 1 – Ubuntu WAF Deployment
- Deployed Ubuntu Server in PNETLab.
- Configured three network interfaces.
- Assigned static IP addresses.
- Configured management and application routing.
- Verified connectivity between the WAF, firewall and backend servers.

### Stage 2 – NGINX Installation
- Installed NGINX.
- Verified service operation.
- Confirmed HTTP listener availability.
- Configured NGINX as a reverse proxy.

### Stage 3 – ModSecurity Integration
- Installed ModSecurity v3.
- Installed the NGINX ModSecurity connector.
- Loaded the ModSecurity module into NGINX.
- Configured the ModSecurity engine.
- Resolved configuration compatibility issues between ModSecurity v3 and the recommended configuration file.

### Stage 4 – OWASP Core Rule Set Integration
- Installed OWASP CRS 3.3.2.
- Integrated CRS setup and rule files with ModSecurity.
- Successfully loaded 909 local rules.
- Configured DetectionOnly mode for initial testing.

### Stage 5 – Palo Alto Firewall Integration
- Created a security policy permitting HTTP traffic from the CLIENT zone to the WAF-FRONTEND zone.
- Configured an explicit TCP port 80 service.
- Enabled session-end traffic logging.
- Verified permitted traffic through Palo Alto Monitor logs.

### Stage 6 – Linux Routing and Connectivity
- Identified an asymmetric routing issue affecting client-to-WAF communication.
- Analysed the Linux routing table using `ip route get`.
- Implemented a static route for the client subnet through the Palo Alto firewall.
- Configured persistent routing using Netplan.

### Stage 7 – SQL Injection Detection
- Enabled ModSecurity audit logging.
- Generated a controlled SQL injection test request from the Windows client.
- Inspected ModSecurity audit logs.
- Verified SQL injection detection using OWASP CRS.

## 5. SQL Injection Detection – Test Results

A controlled SQL injection simulation was submitted through the WAF.

**OWASP CRS detection evidence:**

| Rule ID | Detection | Result |
|---|---|---|
| 920350 | Numeric IP address in Host header | Detected |
| 942100 | SQL injection detected using libinjection | Detected |
| 949110 | Inbound anomaly score exceeded | Detected |

**Observed anomaly score:** 8

**Configured blocking threshold:** 5

The WAF successfully detected the SQL injection pattern and recorded the corresponding CRS rule matches in the ModSecurity audit log.

The engine was operating in DetectionOnly mode during this test. Consequently, the WAF detected and logged the suspicious request without actively blocking it.

## 6. Key Learning Outcomes

This lab provides practical experience in:

- Deploying an on-premises Web Application Firewall.
- Understanding NGINX reverse proxy architecture.
- Integrating ModSecurity with NGINX.
- Implementing OWASP CRS rules.
- Understanding SQL injection detection and anomaly scoring.
- Analysing ModSecurity audit logs.
- Configuring Palo Alto security policies for WAF traffic.
- Troubleshooting Linux multi-interface routing.
- Understanding the interaction between network firewalls, WAFs and load balancers.

## 7. Planned Enhancements

The lab will progressively expand to include:

1. Cross-Site Scripting (XSS) detection.
2. Path traversal detection.
3. ModSecurity blocking mode.
4. OWASP CRS tuning and false-positive management.
5. HTTPS termination and TLS inspection at the WAF.
6. Secure WAF-to-HAProxy communication.
7. WAF logging and monitoring using Zabbix and Grafana.
8. High availability and WAF resilience testing.
9. Cloud WAF integration using Cloudflare, Akamai and AWS WAF.
10. F5 BIG-IP Advanced WAF exploration.

## 8. Project Objective

The ultimate objective is to build practical knowledge of enterprise Web Application Firewall deployment, application-layer threat detection, prevention, monitoring and integration with existing network security and application delivery infrastructure.

This is an ongoing hands-on learning project, with implementation evidence, configuration examples and test results documented as each stage is completed.

---

**Environment:** PNETLab | VMware Workstation

**Project Category:** Network Security | Application Delivery | Web Application Security
