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

## 13. Zabbix Web Frontend Configuration

After starting Zabbix Server, Zabbix Agent 2 and Apache2, the web frontend was accessed from the Windows host using:

```text
http://192.168.56.207/zabbix/
```

The Zabbix 8.0 initial configuration wizard was successfully displayed.

### 13.1 Configure Database Connection

The frontend initially displayed MySQL as the default database type.

Since PostgreSQL 18 had already been installed and configured, PostgreSQL was selected.

Database configuration:

| Parameter | Value |
|---|---|
| Database type | PostgreSQL |
| Database host | localhost |
| Database port | 0 (default) |
| Database name | zabbix |
| Database schema | Blank |
| Database user | zabbix |
| Database password | Configured PostgreSQL password |
| Database TLS | Disabled for this isolated lab |

The database connection was accepted successfully.

### 13.2 Configure Zabbix Frontend Settings

The following settings were configured:

| Parameter | Value |
|---|---|
| Zabbix server name | NIC-Monitoring-Lab |
| Default timezone | Indian/Mauritius |
| Default theme | Blue |
| Web interface encryption | Disabled for initial lab deployment |

The pre-installation summary confirmed the PostgreSQL connection parameters and frontend configuration.

### 13.3 Complete Installation and Login

The Zabbix frontend installation completed successfully.

Default initial web login credentials:

```text
Username: Admin
Password: zabbix
```

The default password should be changed immediately after the first login.

---

## 14. Troubleshooting the Zabbix Web Frontend

During initial access, the browser returned an Apache HTTP 404 Not Found response.

The following troubleshooting steps were performed.

### 14.1 Verify Apache Zabbix Configuration

```bash
ls -l /etc/apache2/conf-enabled/ | grep zabbix
```

The Zabbix configuration was found enabled:

```text
zabbix.conf -> ../conf-available/zabbix.conf
```

Inspect the configuration:

```bash
sudo cat /etc/apache2/conf-available/zabbix.conf
```

The configuration contained the following Alias:

```apache
Alias /zabbix /usr/share/zabbix/ui
```

### 14.2 Verify Zabbix Frontend Files

```bash
ls -ld /usr/share/zabbix /usr/share/zabbix/ui
```

Verify the frontend entry point:

```bash
ls -l /usr/share/zabbix/ui/index.php
```

Both the frontend directory and `index.php` were present.

### 14.3 Identify Missing Apache Proxy Modules

Inspect Apache's active configuration:

```bash
sudo apache2ctl -S
```

An error was returned:

```text
Invalid command 'ProxyTimeout'
```

This indicated that the required Apache proxy module was not enabled.

Enable the required modules:

```bash
sudo a2enmod proxy proxy_fcgi
```

Validate Apache configuration:

```bash
sudo apache2ctl configtest
```

Expected result:

```text
Syntax OK
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

### 14.4 Verify the Zabbix URL

Test the frontend locally:

```bash
curl -I http://localhost/zabbix
```

Apache returned:

```text
HTTP/1.1 301 Moved Permanently
```

This redirected the request to `/zabbix/`, which is normal directory URL behaviour.

The Zabbix frontend was subsequently accessed successfully using:

```text
http://192.168.56.207/zabbix/
```

### 14.5 Enable PHP PostgreSQL Support

Initially, PostgreSQL was not available in the Zabbix frontend database type dropdown.

The PHP PostgreSQL extensions were checked:

```bash
php -m | grep -Ei 'pgsql|pdo_pgsql'
```

No output was returned, indicating that the extensions were not loaded.

Install the PHP 8.5 PostgreSQL extension:

```bash
sudo apt install php8.5-pgsql
```

Verify the extensions:

```bash
php -m | grep -Ei 'pgsql|pdo_pgsql'
```

Expected output:

```text
pdo_pgsql
pgsql
```

Restart PHP-FPM and Apache:

```bash
sudo systemctl restart php8.5-fpm apache2
```

Verify PHP-FPM:

```bash
sudo systemctl status php8.5-fpm --no-pager
```

The service was confirmed active and running.

After refreshing the Zabbix setup wizard, PostgreSQL appeared in the database type dropdown.

**Lesson learned:** Installing a database server does not automatically provide the application runtime with database connectivity. The relevant PHP database extension must also be installed and loaded.

---

## 15. First Successful Zabbix Login

After completing the configuration wizard, the Zabbix login page was displayed.

The default administrator credentials were used for the initial login.

The Zabbix Global View dashboard was successfully accessed.

### 15.1 Initial Dashboard Observations

The first dashboard displayed monitoring information from the Zabbix server itself.

Initial observations included:

| Parameter | Observed value |
|---|---|
| Zabbix Server | Running |
| Zabbix Server version | 8.0.1 |
| Frontend version | 8.0.1 |
| Number of hosts | 1 |
| Available hosts | 1 |
| Enabled items | 152 |
| Disabled items | 0 |
| Not supported items | 11 |
| Memory utilisation | Approximately 14.37% |
| CPU utilisation | Approximately 2.21% |

The dashboard also displayed:

- Top hosts by CPU utilisation.
- System information.
- Host availability.
- Problems by severity.
- Memory and CPU utilisation graphs.
- Values per second.

These observations confirm that the monitoring platform is collecting information from its own Zabbix server.

**Evidence:** Capture and commit the initial Zabbix Global View dashboard screenshot.

Suggested screenshot filename:

```text
zabbix-global-dashboard.png
```

---

## 16. Current Implementation Status

| Component | Status |
|---|---|
| Ubuntu Server 26.04.1 LTS | Completed |
| Static IP configuration | Completed |
| PostgreSQL 18 | Completed |
| Zabbix Server 8.0.1 | Completed |
| Zabbix Agent 2 | Completed |
| Apache2 | Completed |
| PHP 8.5 and PHP-FPM | Completed |
| PHP PostgreSQL extension | Completed |
| Database schema import | Completed |
| Zabbix frontend configuration | Completed |
| Initial administrator login | Completed |
| Global View dashboard access | Completed |
| Infrastructure device onboarding | Pending |
| Grafana installation | Pending |
| Grafana-Zabbix integration | Pending |
| Infrastructure dashboards | Pending |

---

## 17. Next Implementation Phase: Infrastructure Monitoring

The next phase will focus on integrating the monitoring server with the existing PNETLab infrastructure.

Planned monitoring targets:

1. Zabbix monitoring server using Agent 2.
2. Cisco routers and switches using SNMP and ICMP.
3. Palo Alto VM-Series firewall.
4. Ubuntu NGINX/ModSecurity WAF.
5. HAProxy load balancer.
6. Windows IIS application servers.

Monitoring objectives include:

- Device availability and uptime.
- CPU and memory utilisation.
- Disk utilisation.
- Network interface status and bandwidth.
- Interface errors and packet drops.
- Application delivery service availability.
- Monitoring alerts and event history.

Grafana will subsequently be integrated with Zabbix to provide visual infrastructure dashboards.

The longer-term roadmap will extend into API monitoring, application availability monitoring, synthetic monitoring and application performance monitoring.
---

## HAProxy Server Monitoring Integration

### Environment

| Parameter | Configuration |
|---|---|
| Server | HAProxy |
| Operating System | Ubuntu Server 22.04 |
| Management IP | 192.168.56.205 |
| Monitoring Server | 192.168.56.207 |
| Monitoring Agent | Zabbix Agent 2 |
| Agent Version | 8.0.1 |
| Agent Port | TCP 10050 |

### Implementation

1. Installed the official Zabbix 8.0 repository for Ubuntu 22.04.
2. Installed Zabbix Agent 2 version 8.0.1.
3. Configured the agent to communicate with the Zabbix monitoring server.
4. Configured the agent hostname as `HAProxy`.
5. Enabled and started the Zabbix Agent 2 service.
6. Verified that the agent was listening on TCP port 10050.
7. Installed Zabbix Get on the monitoring server.
8. Successfully tested agent connectivity using:

```bash
zabbix_get -s 192.168.56.205 -k agent.ping
```

Expected response:

```text
1
```

9. Added HAProxy as a monitored host in Zabbix.
10. Linked the `Linux by Zabbix agent` template.
11. Confirmed green ZBX availability and successful collection of Linux monitoring metrics.

### Monitoring Evidence

Screenshots:
- `screenshots/haproxy-host-availability.png`
- `screenshots/haproxy-latest-data.png`

### Monitoring Metrics

The Linux template provides visibility into:
- CPU utilisation and CPU states.
- Available memory and memory utilisation.
- Disk utilisation and filesystem capacity.
- Network interface traffic.
- System load and uptime.
- Other operating system health indicators.

**Implementation status:** HAProxy successfully integrated into Zabbix monitoring. Actual metric collection verified through Latest data.

**Lab purpose:** Build practical skills in infrastructure monitoring, observability, availability management and proactive incident detection using open-source monitoring technologies.
