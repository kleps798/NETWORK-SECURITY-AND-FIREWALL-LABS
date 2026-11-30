# Palo Alto Networks – Lab 01
## VM-Series Deployment and Network Foundation

### 1. Lab Overview

This lab documents the deployment and initial configuration of a Palo Alto Networks VM-Series firewall using **PAN-OS 11.2.5** in PNETLab.

The objective was to deploy the virtual firewall, configure Layer 3 interfaces, establish security zones, configure virtual routing and validate connectivity between the firewall and its directly connected networks.

**Lab Environment**
- Firewall: Palo Alto Networks VM-Series
- PAN-OS: 11.2.5
- Lab platform: PNETLab
- Virtualisation: VMware Workstation
- Firewall management: Web GUI and CLI
- Connected devices: Cisco IOSv ISP router, Linux DMZ server and VPCS internal host

### 2. Network Topology

The lab consists of three firewall network segments:

- TRUST – Internal user network
- UNTRUST – ISP-facing network
- DMZ – Server network

See the PNETLab topology screenshot in the `screenshots` directory.

### 3. IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask | Gateway |
|---|---|---|---|---|
| ISP Router | Gi0/0 | 203.0.113.1 | /24 | - |
| Palo Alto | Ethernet1/1 | 203.0.113.2 | /24 | - |
| Palo Alto | Ethernet1/2 | 192.168.10.1 | /24 | - |
| TRUST Laptop | VPCS | 192.168.10.10 | /24 | 192.168.10.1 |
| Palo Alto | Ethernet1/3 | 172.16.10.1 | /24 | - |
| DMZ Linux Server | Network interface | 172.16.10.10 | /24 | 172.16.10.1 |

### 4. Firewall Interface Configuration

Three Layer 3 interfaces were configured:

| Interface | Zone | Virtual Router | IP Address |
|---|---|---|---|
| Ethernet1/1 | UNTRUST | VR-EDGE | 203.0.113.2/24 |
| Ethernet1/2 | TRUST | VR-EDGE | 192.168.10.1/24 |
| Ethernet1/3 | DMZ | VR-EDGE | 172.16.10.1/24 |

An interface management profile named `Allow-Ping` was configured to permit ICMP responses on the interfaces used for connectivity testing.

### 5. Security Zones

The following security zones were created:

- **TRUST:** Internal LAN network.
- **UNTRUST:** External ISP-facing network.
- **DMZ:** Network hosting the Linux server.

All three interfaces were associated with the dedicated virtual router `VR-EDGE`.

### 6. Virtual Routing Configuration

A virtual router named `VR-EDGE` was created.

A static default route was configured:

| Parameter | Value |
|---|---|
| Route Name | DEFAULT-ROUTE |
| Destination | 0.0.0.0/0 |
| Next Hop | 203.0.113.1 |
| Interface | ethernet1/1 |
| Metric | 10 |

The route was verified in the routing table as an active static route (`A S`).

### 7. Connectivity Verification

The following tests were successfully completed:

**ISP next-hop connectivity**

```bash
ping source 203.0.113.2 host 203.0.113.1
```

Result: Successful replies from the ISP router.

**TRUST gateway connectivity**

The internal VPCS host successfully pinged the Palo Alto TRUST gateway:

```text
192.168.10.1
```

**DMZ gateway connectivity**

From the Palo Alto CLI:

```bash
ping source 172.16.10.1 host 172.16.10.10
```

Result: Successful ICMP replies from the Linux DMZ server.

**Routing table verification**

```bash
show routing route
```

**Interface verification**

```bash
show interface all
```

### 8. Important Troubleshooting Lessons

**Candidate configuration versus running configuration**

Palo Alto maintains candidate and running configurations. Changes made through the GUI or CLI must be committed before they become active.

The following operational checks were useful:

```bash
show config diff
show jobs all
show routing route
```

A successful commit was required to activate the interface and routing configuration.

**Interface Management Profiles**

Pinging a firewall interface is traffic destined for the firewall itself. The appropriate Interface Management Profile must permit ICMP.

This is different from permitting traffic to pass through the firewall, which requires a security policy.

### 9. Lab 01 Completion Status

Completed:
- VM-Series deployment and initialisation.
- Web GUI and CLI access.
- Layer 3 interface configuration.
- TRUST, UNTRUST and DMZ zone creation.
- Virtual router configuration.
- Static default route installation.
- ISP next-hop connectivity test.
- TRUST and DMZ gateway connectivity tests.

Not yet covered in this lab:
- Inter-zone security policies.
- Source NAT and destination NAT.
- End-to-end traffic forwarding.
- Traffic log analysis.
- Advanced threat inspection.

These will be covered in subsequent labs.

### 10. Screenshots and Evidence

The `screenshots` directory contains:

1. `01-pnetlab-topology.png` – PNETLab network topology.
2. `02-paloalto-gui.png` – Palo Alto GUI configuration.
3. `03-cli-verification.png` – CLI routing and connectivity verification.

### 11. Next Learning Activities

- Lab 02 – Palo Alto Security Policy Configuration.
- Lab 03 – NAT Configuration.
- Lab 04 – Inter-Zone Traffic Control.
- Lab 05 – Traffic Logs and Monitoring.
- Lab 06 – Application Visibility and Security Profiles.

---

**Learning by doing. Building practical enterprise network security skills one lab at a time.**
