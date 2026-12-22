# Infrastructure Monitoring & Observability Lab
## Ubuntu Server 26.04.1 LTS + Zabbix 8.0 + PostgreSQL

### 1. Lab Overview

This lab introduces infrastructure monitoring and observability using Zabbix, PostgreSQL and Grafana.

The objective is to build a centralised monitoring platform that can monitor network devices, servers, security infrastructure and application delivery components in an enterprise environment.

The monitoring platform will eventually integrate with the existing PNETLab environment, which includes Palo Alto, HAProxy, NGINX/ModSecurity WAF and Windows IIS servers.

**Current implementation status:** Ubuntu Server installed, Zabbix packages installed, PostgreSQL database configured and Zabbix services enabled and started. Service health and web frontend access are the next validation steps.

---

### 2. Virtual Machine Specifications

The monitoring server was deployed as a new virtual machine in the existing VMware Workstation environment.

| Component | Configuration |
|---|---|
| VM Name | Zabbix-Grafana-Monitoring |
| Hostname | test-zabbix-mon01 |
| Hypervisor | VMware Workstation 25H2 |
| Operating System | Ubuntu Server 26.04.1 LTS |
| vCPU | 2 |
| RAM | 8 GB |
| Virtual Disk | 80 GB, thin provisioned |
| Network | NAT / VMnet8 |
| Network Interface | ens33 |
| Static IP | 192.168.56.207/24 |
| Default Gateway | 192.168.56.2 |
| DNS Servers | 8.8.8.8, 1.1.1.1 |
| Linux User | zabbixadmin |

**Important:** Verify that `192.168.56.207` is excluded from or reserved outside the VMware DHCP allocation range to prevent an IP address conflict.

---

### 3. Ubuntu Server Installation

1. Download the Ubuntu Server ISO from the official Ubuntu website.
2. Create a new virtual machine in VMware Workstation.
3. Allocate 2 vCPUs, 8 GB RAM and an 80 GB thin-provisioned virtual disk.
4. Connect the VM to the existing VMware NAT network (VMnet8).
5. Boot from the Ubuntu Server ISO.
6. Complete the Ubuntu installation:
   - Configure the hostname as `test-zabbix-mon01`.
   - Create the Linux administrative user `zabbixadmin`.
   - Configure the network interface `ens33` with the static IP details above.
   - Use the standard Ubuntu Server installation.
   - Use the guided disk configuration with LVM.
7. Complete the installation and reboot into Ubuntu.

### 4. Initial Ubuntu Configuration and Validation

Log in using the administrative account.

Check the operating system and hostname:

```bash
hostnamectl
```

Check the IP configuration:

```bash
ip addr show ens33
ip route
```

Test connectivity to the VMware NAT gateway:

```bash
ping -c 4 192.168.56.2
```

Test internet connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution:

```bash
ping -c 4 google.com
```

Update the Ubuntu package repositories and installed packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Reboot after the upgrade:

```bash
sudo reboot
```

After reboot, validate system resources:

```bash
uptime
free -h
df -h
```

---

### 5. Zabbix Repository Configuration

The official Zabbix 8.0 repository was added to Ubuntu.

Download the repository package:

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu26.04_all.deb
```

Install the repository package:

```bash
sudo dpkg -i zabbix-release_latest+ubuntu26.04_all.deb
```

Refresh the package index:

```bash
sudo apt update
```

Verify package availability:

```bash
apt policy zabbix-server-pgsql
```

The installed repository offered Zabbix 8.0.1 packages for Ubuntu 26.04.

---

### 6. Install Zabbix Server and Supporting Components

Install PostgreSQL, Zabbix Server, SQL scripts, the web frontend, Apache configuration and Zabbix Agent 2:

```bash
sudo apt install postgresql zabbix-server-pgsql zabbix-sql-scripts zabbix-frontend-php zabbix-apache-conf zabbix-agent2
```

**Components installed:**

| Component | Purpose |
|---|---|
| Zabbix Server | Core monitoring engine; processes collected monitoring data and generates alerts. |
| PostgreSQL | Relational database used to store Zabbix configuration, history and monitoring information. |
| Zabbix SQL Scripts | Database schema and initial data required by Zabbix. |
| Zabbix Frontend | Web interface used to configure and manage monitoring. |
| Apache2 | Web server that delivers the Zabbix frontend. |
| PHP | Application runtime required by the Zabbix frontend. |
| Zabbix Agent 2 | Collects monitoring information from the local server and monitored hosts. |

---

### 7. PostgreSQL Database Configuration

#### 7.1 Verify PostgreSQL

Check the PostgreSQL cluster:

```bash
sudo pg_lsclusters
```

Expected result includes a cluster similar to:

```text
Ver Cluster Port Status Owner
18  main    5432 online postgres
```

The PostgreSQL cluster was confirmed online on port 5432.

#### 7.2 Create the Zabbix database user

```bash
sudo -u postgres createuser --pwprompt zabbix
```

Enter a strong database password when prompted. Keep this password secure.

#### 7.3 Create the Zabbix database

```bash
sudo -u postgres createdb -O zabbix zabbix
```

This creates the database named `zabbix` and assigns ownership to the `zabbix` database user.

#### 7.4 Import the Zabbix database schema

```bash
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```

This command decompresses and imports the initial Zabbix SQL schema into PostgreSQL.

The import completed without errors.

#### 7.5 Verify the database tables

```bash
sudo -u postgres psql -d zabbix -c '\dt'
```

The command returned the Zabbix database tables, including services, sessions, trends and triggers.

---

### 8. Configure Zabbix Server Database Credentials

Open the Zabbix Server configuration file:

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Locate and configure the database settings:

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=YOUR_DATABASE_PASSWORD
```

Replace `YOUR_DATABASE_PASSWORD` with the password configured when creating the PostgreSQL user.

Save and exit Nano:

- `Ctrl + O`, then Enter.
- `Ctrl + X`.

**Security note:** Never commit database passwords, secrets or credentials to GitHub. Keep the real password only in the server configuration and a secure password manager.

---

### 9. Enable and Start the Services

Enable and start Zabbix Server, Zabbix Agent 2 and Apache2:

```bash
sudo systemctl enable --now zabbix-server zabbix-agent2 apache2
```

This enables the services to start automatically at boot and starts them immediately.

The command completed successfully. Individual service health checks are the next validation task.

---

### 10. Current Deployment Status

| Task | Status |
|---|---|
| VMware monitoring VM created | Completed |
| Ubuntu Server installed | Completed |
| Static management IP configured | Completed |
| Internet and DNS connectivity tested | Completed |
| Ubuntu packages updated | Completed |
| Zabbix repository configured | Completed |
| PostgreSQL installed | Completed |
| Zabbix Server packages installed | Completed |
| Zabbix Agent 2 installed | Completed |
| Apache and PHP frontend components installed | Completed |
| PostgreSQL cluster verified online | Completed |
| Zabbix database user created | Completed |
| Zabbix database created | Completed |
| Zabbix schema imported | Completed |
| Database tables verified | Completed |
| Zabbix database credentials configured | Completed |
| Services enabled and started | Command completed; health verification pending |
| Zabbix web frontend setup | Pending |
| Grafana installation and integration | Pending |
| Network and server device onboarding | Pending |

---

### 11. Planned Monitoring Architecture

The monitoring platform will be integrated with the existing PNETLab environment.

Planned monitoring targets:

- Palo Alto VM-Series firewall.
- Cisco routers and switches.
- Ubuntu NGINX/ModSecurity WAF.
- HAProxy load balancer.
- Windows IIS application servers.
- Application HTTP/HTTPS availability and response times.
- Network connectivity, packet loss and interface utilisation.

Grafana will subsequently be integrated with Zabbix to provide visual dashboards and operational visibility.

### 12. Future Lab Exercises

Planned practical exercises include:

1. Monitor network device availability using ICMP and SNMP.
2. Monitor CPU, memory and interface utilisation.
3. Monitor Linux and Windows server resources.
4. Monitor NGINX, HAProxy and IIS service availability.
5. Configure alerts and notifications.
6. Build Grafana infrastructure dashboards.
7. Simulate controlled service failures and observe alert generation.
8. Develop an enterprise-style monitoring dashboard.


### 9.1 Service Health Verification

After enabling and starting the services, their status was verified using:

```bash
sudo systemctl status zabbix-server zabbix-agent2 apache2 --no-pager
```

All three services were confirmed as `active (running)`:

- Zabbix Server — Running
- Zabbix Agent 2 — Running (version 8.0.1)
- Apache2 — Running

This confirms that the Zabbix monitoring engine, local monitoring agent and web server are running successfully.

**Next milestone:** Access the Zabbix frontend at `http://192.168.56.207/zabbix` and complete the initial web configuration.
---

**Lab purpose:** Build practical skills in infrastructure monitoring, observability, availability management and proactive incident detection using open-source monitoring technologies.
