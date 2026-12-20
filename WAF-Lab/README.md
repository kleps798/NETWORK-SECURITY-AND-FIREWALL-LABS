# Web Application Firewall (WAF) Lab

## NGINX | ModSecurity | OWASP Core Rule Set | Palo Alto | HAProxy | IIS

## 1. Project Overview

This lab demonstrates the deployment and integration of an on-premises Web Application Firewall (WAF) using NGINX, ModSecurity v3 and the OWASP Core Rule Set (CRS).

The objective is to understand how Web Application Firewalls protect web applications against common application-layer attacks, inspect HTTP/S traffic, detect malicious requests and enforce security policies.

The lab extends an existing enterprise network security and application delivery environment built using PNETLab and VMware.

It combines network perimeter security, application delivery, reverse proxy technology, TLS encryption and web application security into one integrated architecture.

The implementation demonstrates how a dedicated WAF can be introduced into an existing enterprise environment without replacing the perimeter firewall or application load balancer.

## 2. Lab Architecture

### Traffic Flow

**Windows Client → Palo Alto VM-Series Firewall → NGINX + ModSecurity WAF → HAProxy Load Balancer → IIS Web Servers**

### Network Components

| Component | IP Address | Function |
|---|---|---|
| Windows Client | 192.168.20.10 | Client accessing web applications |
| Palo Alto Firewall | 192.168.20.1 / 192.168.30.1 | Network perimeter security |
| NGINX WAF Frontend | 192.168.30.10 | Receives HTTPS traffic and performs reverse proxy processing |
| NGINX WAF Backend | 192.168.10.101 | WAF connectivity to application network |
| HAProxy | 192.168.10.100 | Application load balancing and backend health checks |
| IIS WEB1 | 192.168.10.11 | Backend web server |
| IIS WEB2 | 192.168.10.12 | Backend web server |

### WAF Network Interfaces

The Ubuntu WAF VM uses three network interfaces:

- `ens3` – Backend application network.
- `ens4` – Frontend network connected to the Palo Alto firewall.
- `ens5` – Management network.

### Logical Architecture

The WAF introduces an additional application security inspection layer between the perimeter firewall and the application delivery infrastructure.

The components have distinct responsibilities:

- **Palo Alto:** Network perimeter security, zone-based policies and traffic control.
- **NGINX:** HTTPS termination, HTTP request handling and reverse proxy functionality.
- **ModSecurity:** Web application security inspection engine.
- **OWASP CRS:** Collection of security rules used to detect and block common web attacks.
- **HAProxy:** Application load balancing, backend health checks and traffic distribution.
- **IIS:** Hosts the backend web applications.

ModSecurity is integrated into NGINX through the ModSecurity NGINX connector. It is not a separate network hop in this architecture.

## 3. Technologies Used

| Technology | Version / Platform | Purpose |
|---|---|---|
| Ubuntu Server | 22.04 LTS | WAF operating system |
| NGINX | 1.18.0 | Web server and reverse proxy |
| ModSecurity | 3.0.6 | Web Application Firewall engine |
| ModSecurity NGINX Connector | 1.0.4 | Integrates ModSecurity with NGINX |
| OWASP CRS | 3.3.2 | Web attack detection and prevention rules |
| Palo Alto VM-Series | PAN-OS 11.2.5 | Network firewall |
| HAProxy | 2.4.30 | Application delivery and load balancing |
| Microsoft IIS | Windows Server | Backend web applications |
| OpenSSL | 3.0.2 | Internal CA and TLS certificate management |
| PNETLab | Virtual lab environment | Network simulation |
| VMware Workstation | Virtualisation platform | Infrastructure hosting |

## 4. Implementation Stages

### Stage 1 – Ubuntu WAF Deployment

- Deployed Ubuntu Server in PNETLab.
- Configured three network interfaces.
- Assigned static IP addresses.
- Configured management and application routing.
- Verified connectivity between the WAF, firewall and backend servers.

**Network interface verification:**

```bash
ip addr show
```

Displays interface names, IP addresses and operational state.

**Routing table verification:**

```bash
ip route
```

Displays the active routing table, including connected networks and configured static routes.

**Verify the route towards the client network:**

```bash
ip route get 192.168.20.10
```

This identifies the interface and next-hop gateway Linux will use to reach the Windows client.

**Connectivity testing:**

```bash
ping -c 4 192.168.30.1
ping -c 4 192.168.10.100
ping -c 4 192.168.10.11
ping -c 4 192.168.10.12
```

### Stage 2 – NGINX Installation

- Installed NGINX.
- Verified service operation.
- Confirmed HTTP listener availability.
- Configured NGINX as a reverse proxy.

**Install NGINX:**

```bash
sudo apt update
sudo apt install nginx -y
```

**Check service status:**

```bash
sudo systemctl status nginx
```

**Verify listening ports:**

```bash
sudo ss -tulnp | grep nginx
```

**Validate the configuration:**

```bash
sudo nginx -t
```

**Reload NGINX after configuration changes:**

```bash
sudo systemctl reload nginx
```

NGINX acts as the WAF's HTTP processing and reverse proxy layer. The ModSecurity connector allows the security engine to inspect requests handled by NGINX.

### Stage 3 – ModSecurity Integration

- Installed ModSecurity v3.
- Installed the NGINX ModSecurity connector.
- Loaded the ModSecurity module into NGINX.
- Configured the ModSecurity engine.
- Resolved configuration compatibility issues between ModSecurity v3 and the recommended configuration file.

**Verify the loaded NGINX modules and configuration:**

```bash
sudo nginx -T
```

This displays the active NGINX configuration, including enabled modules and virtual host settings.

**Verify ModSecurity loading:**

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

The NGINX error log confirmed the ModSecurity connector was loaded successfully.

The WAF implementation used:

- ModSecurity v3.0.6.
- ModSecurity NGINX connector v1.0.4.

### Stage 4 – OWASP Core Rule Set Integration

- Installed OWASP CRS 3.3.2.
- Integrated CRS setup and rule files with ModSecurity.
- Successfully loaded 909 local rules.
- Configured DetectionOnly mode for initial testing.

**ModSecurity main configuration:**

File:

`/etc/nginx/modsec-main.conf`

Relevant configuration:

```apache
Include /etc/modsecurity/modsecurity.conf
Include /etc/modsecurity/crs/crs-setup.conf
Include /usr/share/modsecurity-crs/rules/*.conf
```

The configuration loads:

1. Main ModSecurity configuration.
2. OWASP CRS setup configuration.
3. OWASP CRS security rules.

**Verify the active ModSecurity engine mode:**

```bash
grep -n '^SecRuleEngine' /etc/modsecurity/modsecurity.conf
```

Initially, the engine was configured as:

```apache
SecRuleEngine DetectionOnly
```

In DetectionOnly mode, suspicious requests are inspected and logged but are not actively blocked by ModSecurity.

**Verify loaded rules:**

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

Successful integration was confirmed by the NGINX startup message indicating:

```text
ModSecurity-nginx v1.0.4
rules loaded inline/local/remote: 0/909/0
libmodsecurity3 version 3.0.6
```

### Stage 5 – Palo Alto Firewall Integration

- Created a security policy permitting HTTP and HTTPS traffic from the CLIENT zone to the WAF-FRONTEND zone.
- Configured explicit TCP services for ports 80 and 443.
- Enabled session-end traffic logging.
- Verified permitted traffic through Palo Alto Monitor logs.

The WAF was placed in a dedicated frontend network behind the Palo Alto firewall.

This allows the perimeter firewall to control which clients can access the WAF before application-layer inspection takes place.

**Security policy design:**

| Source Zone | Destination Zone | Destination | Services | Action |
|---|---|---|---|---|
| CLIENT | WAF-FRONTEND | 192.168.30.10 | TCP/80 and TCP/443 | Allow |

The WAF also requires access to the application network to communicate with HAProxy.

**Important:** The firewall controls network connectivity, while ModSecurity inspects HTTP requests for application-layer attacks.

### Stage 6 – Linux Routing and Connectivity

- Identified an asymmetric routing issue affecting client-to-WAF communication.
- Analysed the Linux routing table using `ip route get`.
- Implemented a static route for the client subnet through the Palo Alto firewall.
- Configured persistent routing using Netplan.

The WAF uses multiple network interfaces, making correct routing important.

**Inspect routing information:**

```bash
ip route
```

**Inspect the route towards the client:**

```bash
ip route get 192.168.20.10
```

**Inspect interface connectivity:**

```bash
ip link show
```

Persistent network configuration was implemented using:

`/etc/netplan/50-cloud-init.yaml`

The route towards the client subnet was configured through the Palo Alto WAF-facing gateway:

```yaml
routes:
  - to: 192.168.20.0/24
    via: 192.168.30.1
```

**Validate and apply Netplan configuration:**

```bash
sudo netplan generate
sudo netplan apply
```

The configuration ensures return traffic towards the client subnet uses the intended Palo Alto-facing interface.

### Stage 7 – SQL Injection Detection

- Enabled ModSecurity audit logging.
- Generated a controlled SQL injection test request.
- Inspected ModSecurity audit logs.
- Verified SQL injection detection using OWASP CRS.
- Confirmed the request was permitted while operating in DetectionOnly mode.

**Controlled SQL injection test:**

```bash
curl -i "http://192.168.30.10/?id=1%27%20OR%20%271%27=%271"
```

The request was designed to simulate a common SQL injection pattern using a harmless test payload.

**Inspect ModSecurity audit logs:**

```bash
sudo grep -E '942100|949110' /var/log/modsecurity/audit.log | tail -10
```

**Observed OWASP CRS detection evidence:**

| Rule ID | Detection | Result |
|---|---|---|
| 920350 | Numeric IP address in Host header | Detected |
| 942100 | SQL injection detected using libinjection | Detected |
| 949110 | Inbound anomaly score exceeded | Detected |

**Observed anomaly score:** 8 in the initial test.

**Configured blocking threshold:** 5.

The WAF successfully detected the SQL injection pattern and recorded the corresponding CRS rule matches in the ModSecurity audit log.

The engine was operating in DetectionOnly mode during this test. Consequently, the WAF detected and logged the suspicious request without actively blocking it.

The backend application returned HTTP 200 OK, demonstrating that detection had taken place without enforcement.

### Stage 8 – Internal PKI and HTTPS Implementation

A private Root Certificate Authority was established using OpenSSL to provide trusted certificates for the WAF and HAProxy components.

The objective was to implement encrypted communication and certificate validation between the application delivery components.

#### 8.1 Internal Certificate Authority

The internal CA was created using OpenSSL.

The CA directory structure was:

```text
/root/waf-pki/
├── ca/
├── certs/
└── private/
```

The Root CA private key was encrypted and protected with restrictive file permissions.

The CA was used to sign server certificates for:

- NGINX WAF: `waf.lab.local`
- HAProxy: `haproxy.lab.local`

The certificates included Subject Alternative Names (SANs) for their respective DNS names and IP addresses.

**Inspect the Root CA certificate:**

```bash
openssl x509 \
-in /root/waf-pki/ca/waf-root-ca.crt \
-noout -text
```

**Verify the WAF server certificate:**

```bash
openssl x509 \
-in /root/waf-pki/certs/waf-server.crt \
-noout -text
```

The CA private key remained on the WAF system and was not copied to HAProxy.

#### 8.2 NGINX HTTPS Configuration

NGINX was configured to accept HTTPS connections using the CA-signed WAF server certificate.

The following configuration was implemented:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name waf.lab.local;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    server_name waf.lab.local;

    ssl_certificate /etc/nginx/ssl/waf-server.crt;
    ssl_certificate_key /etc/nginx/ssl/waf-server.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec-main.conf;

    location / {
        proxy_pass https://haproxy.lab.local;

        proxy_ssl_server_name on;
        proxy_ssl_name haproxy.lab.local;

        proxy_ssl_verify on;
        proxy_ssl_trusted_certificate /etc/nginx/ssl/lab-root-ca.crt;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Configuration explanation:**

- Port 80 redirects incoming HTTP requests to HTTPS.
- Port 443 accepts encrypted HTTPS connections.
- `ssl_certificate` specifies the WAF server certificate.
- `ssl_certificate_key` specifies the WAF private key.
- TLS 1.2 and TLS 1.3 are enabled.
- `modsecurity on` enables ModSecurity inspection.
- `proxy_pass` forwards application requests to HAProxy over HTTPS.
- `proxy_ssl_verify on` enables upstream certificate verification.
- `proxy_ssl_trusted_certificate` specifies the trusted Root CA certificate.
- `proxy_ssl_name` specifies the expected upstream certificate identity.

**Validate the NGINX configuration:**

```bash
sudo nginx -t
```

**Reload NGINX:**

```bash
sudo systemctl reload nginx
```

**Verify the HTTPS listener:**

```bash
sudo ss -tulnp | grep ':443'
```

#### 8.3 HAProxy Frontend Certificate

HAProxy was configured with a CA-signed frontend certificate for:

`haproxy.lab.local`

The certificate and private key were combined into a PEM file for HAProxy.

The HTTPS frontend binding was updated to use the new certificate:

```haproxy
bind 192.168.10.100:443 ssl crt /etc/haproxy/certs/waf-integration/haproxy-waf.pem
```

**Validate HAProxy configuration:**

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

**Reload HAProxy:**

```bash
sudo systemctl reload haproxy
```

**Inspect the certificate presented by HAProxy:**

```bash
openssl s_client \
-connect haproxy.lab.local:443 \
-servername haproxy.lab.local \
-CAfile /etc/nginx/ssl/lab-root-ca.crt \
-verify_hostname haproxy.lab.local \
-verify_return_error </dev/null
```

Successful certificate validation returned:

```text
Verification: OK
Verify return code: 0 (ok)
```

This confirmed that the WAF successfully trusted and verified the HAProxy server certificate.

#### 8.4 End-to-End HTTPS Validation

The WAF HTTPS listener was tested locally using the correct hostname and trusted Root CA.

```bash
curl -v \
--cacert /etc/nginx/ssl/lab-root-ca.crt \
--resolve waf.lab.local:443:127.0.0.1 \
https://waf.lab.local/
```

The `--resolve` option maps the hostname to the local WAF address for the test, while preserving the correct hostname for TLS certificate verification and HTTP Host processing.

Successful application response:

```text
HTTP/1.1 200 OK

WELCOME TO WEBSERVER 1
```

This demonstrated successful HTTPS communication through:

NGINX → HAProxy → IIS WEB1.

The WAF certificate was successfully validated against the internal Root CA.

### Stage 9 – SQL Injection Detection and Blocking over HTTPS

After establishing HTTPS communication, the SQL injection test was repeated over the encrypted HTTPS connection.

This verified that ModSecurity continued inspecting requests after TLS termination at NGINX.

#### 9.1 DetectionOnly Mode

Initially, ModSecurity operated in DetectionOnly mode.

```apache
SecRuleEngine DetectionOnly
```

The controlled SQL injection request was submitted over HTTPS:

```bash
curl -i \
--cacert /etc/nginx/ssl/lab-root-ca.crt \
--resolve waf.lab.local:443:127.0.0.1 \
"https://waf.lab.local/?id=1%27%20OR%20%271%27=%271"
```

The request was detected and logged but allowed through to the backend application.

The backend returned:

```text
HTTP/1.1 200 OK
```

The audit log confirmed SQL injection detection:

```bash
sudo grep -E '942100|949110' /var/log/modsecurity/audit.log | tail -10
```

Observed rules:

- `942100` – SQL injection detected using libinjection.
- `949110` – Inbound anomaly score exceeded.

#### 9.2 Enabling Blocking Mode

After confirming successful detection, ModSecurity was changed from DetectionOnly to enforcement mode.

**Back up the existing configuration:**

```bash
sudo cp /etc/modsecurity/modsecurity.conf \
/etc/modsecurity/modsecurity.conf.backup-detection-only
```

**Enable blocking mode:**

```bash
sudo sed -i 's/^SecRuleEngine DetectionOnly$/SecRuleEngine On/' \
/etc/modsecurity/modsecurity.conf
```

**Verify the engine mode:**

```bash
grep -n '^SecRuleEngine' /etc/modsecurity/modsecurity.conf
```

Expected configuration:

```apache
SecRuleEngine On
```

**Validate the NGINX configuration:**

```bash
sudo nginx -t
```

**Reload NGINX:**

```bash
sudo systemctl reload nginx
```

#### 9.3 Blocking Mode Validation

The same controlled SQL injection request was submitted again:

```bash
curl -i \
--cacert /etc/nginx/ssl/lab-root-ca.crt \
--resolve waf.lab.local:443:127.0.0.1 \
"https://waf.lab.local/?id=1%27%20OR%20%271%27=%271"
```

**Observed result:**

```text
HTTP/1.1 403 Forbidden
Server: nginx/1.18.0 (Ubuntu)
```

This confirmed that ModSecurity successfully blocked the suspicious request before it reached the backend application.

#### 9.4 Detection versus Prevention

| Test | ModSecurity Mode | Expected / Observed Result |
|---|---|---|
| Initial SQL injection test | DetectionOnly | HTTP 200 OK |
| SQL injection over HTTPS | DetectionOnly | HTTP 200 OK |
| SQL injection over HTTPS | Blocking mode | HTTP 403 Forbidden |

**Key finding:**

DetectionOnly mode provides visibility into malicious requests without enforcing a block.

Blocking mode enforces the configured security rules and prevents requests that meet the blocking criteria from reaching the backend application.

The successful HTTP 403 response demonstrated the transition from monitoring and detection to active prevention.

## 5. SQL Injection Detection – Test Results

The controlled SQL injection simulation demonstrated the effectiveness of OWASP CRS and ModSecurity.

| Rule ID | Detection | Result |
|---|---|---|
| 920350 | Numeric IP address in Host header | Detected in initial testing |
| 942100 | SQL injection detected using libinjection | Detected |
| 949110 | Inbound anomaly score exceeded | Detected |

**Observed anomaly score:** 8 in initial testing.

**Configured blocking threshold:** 5.

The initial detection test confirmed that ModSecurity identified the SQL injection pattern and recorded the corresponding CRS rule matches.

The subsequent blocking test confirmed that the same controlled payload was rejected with HTTP 403 Forbidden.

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
- Implementing internal PKI using OpenSSL.
- Managing server certificates and certificate trust.
- Configuring HTTPS termination at the WAF.
- Implementing TLS encryption between the WAF and HAProxy.
- Validating upstream certificates and hostnames.
- Understanding the difference between detection and blocking modes.
- Integrating a WAF into an existing application delivery architecture.
- Understanding the separate roles of perimeter firewalls, WAFs and load balancers.

## 7. Production Implementation Considerations

The lab demonstrates the technical foundation for introducing a WAF into an existing enterprise application delivery environment.

For production deployment, the following additional considerations should be addressed:

### 7.1 High Availability

Deploy redundant WAF nodes to eliminate a single point of failure.

Implement a tested failover mechanism and ensure configuration consistency between WAF nodes.

### 7.2 WAF Rule Tuning

Begin with DetectionOnly mode to understand legitimate application traffic.

Analyse false positives, tune application-specific exclusions and progressively introduce blocking policies.

### 7.3 TLS Certificate Management

Use trusted certificates, secure private-key storage, certificate renewal procedures and expiry monitoring.

### 7.4 Logging and Monitoring

Forward WAF audit logs to a central SIEM platform.

Monitor:

- SQL injection and XSS detections.
- Blocked requests.
- HTTP 4xx and 5xx responses.
- Backend availability.
- WAF CPU and memory utilisation.
- Request processing latency.

### 7.5 Application Delivery Resilience

Ensure HAProxy backend health checks, application server availability and WAF failover are tested.

### 7.6 Security Policy Management

Restrict management access, apply least-privilege network policies and maintain configuration backups.

## 8. Planned Enhancements

The following activities will extend the current implementation:

1. Cross-Site Scripting (XSS) detection and validation.
2. Path traversal detection and validation.
3. OWASP CRS tuning and false-positive management.
4. Complete WEB2 backend validation.
5. HAProxy backend failover testing.
6. WAF high availability and resilience testing.
7. Centralised WAF logging and monitoring using Zabbix and Grafana.
8. Cloud WAF integration using Cloudflare, Akamai and AWS WAF.
9. F5 BIG-IP Advanced WAF exploration.
10. Further production-oriented security and performance testing.

## 9. Project Objective

The ultimate objective is to build practical knowledge of enterprise Web Application Firewall deployment, application-layer threat detection, prevention, monitoring and integration with existing network security and application delivery infrastructure.

The lab demonstrates how an on-premises WAF can complement an existing network firewall and application load balancer by providing dedicated application-layer inspection and protection.

This is a hands-on engineering project, with implementation evidence, configuration examples, validation commands and test results documented for future reference and knowledge sharing.


## TLS Certificate Management and Secure Communication

### 1. Internal Certificate Authority (CA)

An internal Root Certificate Authority was established using OpenSSL to provide trusted certificates for the WAF and HAProxy components.

The CA was used to issue server certificates for:

- NGINX WAF: `waf.lab.local`
- HAProxy: `haproxy.lab.local`

The certificates included appropriate Subject Alternative Names (SANs) for DNS names and IP addresses.

**CA directory structure:**

```bash
/root/waf-pki/
├── ca/
├── certs/
└── private/
```

**Verify the Root CA certificate:**

```bash
openssl x509 -in /root/waf-pki/ca/waf-root-ca.crt -noout -text
```

The Root CA private key was protected with encryption and restrictive file permissions. It was retained on the WAF system and was not distributed to other servers.

### 2. WAF HTTPS Configuration

NGINX was configured to accept HTTPS connections using a CA-signed server certificate.

TLS 1.2 and TLS 1.3 were enabled.

HTTP requests arriving on port 80 were redirected to HTTPS on port 443.

**Relevant NGINX configuration:**

```nginx
server {
    listen 80 default_server;
    server_name waf.lab.local;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    server_name waf.lab.local;

    ssl_certificate /etc/nginx/ssl/waf-server.crt;
    ssl_certificate_key /etc/nginx/ssl/waf-server.key;

    ssl_protocols TLSv1.2 TLSv1.3;
}
```

**Validate the NGINX configuration:**

```bash
sudo nginx -t
```

**Reload NGINX:**

```bash
sudo systemctl reload nginx
```

**Verify the HTTPS listener:**

```bash
sudo ss -tulnp | grep ':443'
```

### 3. Secure WAF-to-HAProxy Communication

NGINX was configured to forward application traffic to HAProxy over HTTPS.

Backend certificate validation was enabled using the internal Root CA certificate.

**Relevant NGINX proxy configuration:**

```nginx
location / {
    proxy_pass https://haproxy.lab.local;

    proxy_ssl_server_name on;
    proxy_ssl_name haproxy.lab.local;

    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/nginx/ssl/lab-root-ca.crt;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

**Verify HAProxy's TLS certificate and hostname:**

```bash
openssl s_client \
-connect haproxy.lab.local:443 \
-servername haproxy.lab.local \
-CAfile /etc/nginx/ssl/lab-root-ca.crt \
-verify_hostname haproxy.lab.local \
-verify_return_error </dev/null
```

Expected validation:

```text
Verification: OK
Verify return code: 0 (ok)
```

This confirmed successful certificate-chain and hostname verification.

### 4. End-to-End HTTPS Validation

The WAF HTTPS listener was tested locally using the correct hostname and trusted Root CA.

```bash
curl -v \
--cacert /etc/nginx/ssl/lab-root-ca.crt \
--resolve waf.lab.local:443:127.0.0.1 \
https://waf.lab.local/
```

Successful application response:

```text
HTTP/1.1 200 OK

WELCOME TO WEBSERVER 1
```

This demonstrated successful HTTPS communication through NGINX, HAProxy and the IIS WEB1 backend.

### 5. Security Outcome

The following controls were successfully demonstrated:

- TLS encryption between the client and WAF.
- TLS encryption between NGINX and HAProxy.
- Server certificate verification.
- Hostname verification.
- Trusted CA certificate validation.
- HTTP-to-HTTPS redirection.

The implementation established encrypted and authenticated communication across the WAF-to-application delivery path.

**Repository:** [Network Security & Firewall Labs](https://github.com/kleps798/NETWORK-SECURITY-AND-FIREWALL-LABS)
