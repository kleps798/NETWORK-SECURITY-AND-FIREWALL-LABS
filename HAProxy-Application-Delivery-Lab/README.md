# HAProxy Application Delivery, Load Balancing & High Availability Lab

**Lab Platform:** PNETLab  
**Load Balancer:** HAProxy 2.4.30  
**Operating System:** Ubuntu 22.04 LTS  
**Backend Servers:** Windows Server with IIS  
**Load Balancing Algorithm:** Round Robin  
**Application Protocol:** HTTP  
**Lab Status:** Phase 2 – Backend Health Monitoring and Failover Successfully Tested

---

## 1. Project Overview

This project explores Application Delivery Controller (ADC) concepts through the deployment of HAProxy as an HTTP reverse proxy and load balancer.

My application delivery learning journey initially involved exploring enterprise platforms such as F5 BIG-IP and Citrix NetScaler. However, licensing limitations presented challenges in extending those lab environments.

Rather than putting the learning on hold, I decided to explore HAProxy as an open-source alternative.

Deployed on Ubuntu 22.04 within my PNETLab environment, HAProxy is configured to distribute HTTP client requests across two Windows Server IIS backend servers.

The initial implementation successfully demonstrated Round Robin load balancing. The second phase extended the lab to include backend HTTP health monitoring, failure detection, traffic redistribution and automatic backend recovery.

## 2. Lab Objectives

- Deploy HAProxy on Ubuntu 22.04.
- Configure separate management and application interfaces.
- Integrate two Windows Server IIS backend servers.
- Implement HTTP reverse proxy functionality.
- Configure Layer 7 HTTP load balancing using Round Robin.
- Configure backend HTTP health checks.
- Simulate backend service failure.
- Verify traffic redistribution to the available backend.
- Restore the failed backend and verify automatic recovery.

## 3. Network Architecture

### IP Addressing

| Device | Operating System | Role | IP Address |
|---|---|---|---|
| Windows Client | Windows | HTTP Client | 192.168.10.10 |
| WebServer1 | Windows Server | IIS Backend 1 | 192.168.10.11 |
| WebServer2 | Windows Server | IIS Backend 2 | 192.168.10.12 |
| HAProxy | Ubuntu 22.04 | Management Interface (ens3) | 192.168.56.205 |
| HAProxy | Ubuntu 22.04 | Application Interface (ens4) | 192.168.10.100 |

**Application VIP:** 192.168.10.100:80

**Management Gateway:** 192.168.56.2

### Network Interface Design

HAProxy uses two network interfaces:

- **ens3:** Management connectivity through the VMware NAT network.
- **ens4:** Application traffic between the Windows client and backend IIS servers.

The default route is configured through the management interface, keeping management and application traffic on separate subnets.

## 4. HAProxy Configuration

Configuration file:

`/etc/haproxy/haproxy.cfg`

### Frontend Configuration

The frontend receives incoming HTTP connections on the application VIP.

```haproxy
frontend web_frontend
    bind 192.168.10.100:80
    default_backend web_servers
```

### Backend Configuration

The backend defines the two IIS servers and distributes requests using the Round Robin algorithm.

```haproxy
backend web_servers
    balance roundrobin
    option httpchk GET /
    server web1 192.168.10.11:80 check
    server web2 192.168.10.12:80 check
```

### Configuration Explanation

| Directive | Function |
|---|---|
| `frontend` | Defines the client-facing listener |
| `bind` | Specifies the listening IP and port |
| `default_backend` | Directs requests to the backend pool |
| `backend` | Defines the application server group |
| `balance roundrobin` | Distributes requests sequentially |
| `option httpchk GET /` | Configures HTTP health-check requests |
| `server ... check` | Enables backend server health monitoring |

## 5. Configuration Validation and Service Verification

Before starting HAProxy, the configuration was validated.

Command:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Result:

```text
Configuration file is valid
```

HAProxy service status:

```bash
sudo systemctl status haproxy --no-pager
```

Result:

```text
Active: active (running)
```

### Listener Verification

Command:

```bash
sudo ss -lntp | grep ':80'
```

Observed listener:

```text
LISTEN 0 4096 192.168.10.100:80 0.0.0.0:*
users:(("haproxy",pid=1075,fd=6))
```

This confirmed that HAProxy was listening on the application VIP using TCP port 80.

## 6. Backend Connectivity Testing

Connectivity between HAProxy and both IIS backend servers was verified.

Commands:

```bash
curl http://192.168.10.11
curl http://192.168.10.12
```

Both servers returned their respective IIS web pages.

Each backend was assigned a unique welcome page to identify which server processed an incoming request:

- WebServer1: `WELCOME TO WEBSERVER 1`
- WebServer2: `WELCOME TO WEBSERVER 2`

## 7. Round Robin Load Balancing Verification

Testing was performed from the Windows client using the HAProxy virtual IP.

Command:

```powershell
curl.exe http://192.168.10.100
```

### Extract of Actual Test Results

```text
WELCOME TO WEBSERVER 1
BackendServer 192.168.10.11

WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12

WELCOME TO WEBSERVER 1
BackendServer 192.168.10.11
```

### Observed Result

| Request | Selected Backend |
|---|---|
| 1 | WebServer1 |
| 2 | WebServer2 |
| 3 | WebServer1 |

**Result: Successful Round Robin HTTP load balancing.**

The client accessed a single virtual IP while HAProxy distributed requests across both backend IIS servers.

## 8. Backend Health Monitoring

HAProxy's administrative statistics socket was used to inspect backend server status.

The `socat` utility was installed to communicate with the HAProxy runtime socket.

Command:

```bash
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | grep web_servers
```

### Initial Health Status

Both backend servers reported:

- `UP`
- `L7OK`
- HTTP response code `200`
- `Layer7 check passed`

This confirmed that both IIS servers were available and successfully responding to HAProxy's HTTP health checks.

## 9. Backend Failure Detection and Traffic Failover

A controlled failure scenario was introduced to verify HAProxy's ability to detect an unavailable backend.

### Failure Simulation

On Windows Server 1, the IIS World Wide Web Publishing Service was stopped using PowerShell:

```powershell
Stop-Service W3SVC
```

HAProxy subsequently detected that WebServer1 was no longer accepting HTTP connections.

### Observed Backend Status

| Backend | IP Address | Observed Status |
|---|---|---|
| WebServer1 | 192.168.10.11 | DOWN |
| WebServer2 | 192.168.10.12 | UP |

The HAProxy statistics output showed:

```text
web1 ... DOWN ... Layer4 connection problem
web2 ... UP ... L7OK ... 200
```

WebServer1 was removed from the eligible backend pool while WebServer2 remained operational.

### Traffic Verification During Failure

Five consecutive HTTP requests were sent from the Windows client through the HAProxy VIP.

Command:

```powershell
1..5 | ForEach-Object { curl.exe -s http://192.168.10.100 }
```

Extract of actual results:

```text
WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12

WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12

WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12

WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12

WELCOME TO WEBSERVER 2
Backend Server 192.168.10.12
```

**Result: All five requests were successfully served by WebServer2.**

This demonstrated that HAProxy excluded the unavailable backend and continued forwarding application traffic to the healthy server.

## 10. Backend Recovery and Load Balancing Restoration

After confirming successful failover, IIS was restarted on WebServer1.

Command:

```powershell
Start-Service W3SVC
```

HAProxy's health monitoring detected that WebServer1 had recovered and automatically returned it to the eligible backend pool.

### Recovery Verification

Five additional HTTP requests were sent through the HAProxy VIP.

Observed response sequence:

| Request | Backend |
|---|---|
| 1 | WebServer2 |
| 2 | WebServer1 |
| 3 | WebServer2 |
| 4 | WebServer1 |
| 5 | WebServer2 |

**Result: Successful backend recovery and restoration of Round Robin load balancing.**

No manual backend reconfiguration was required to return WebServer1 to service.

## 11. Technical Concepts Demonstrated

This lab has provided practical experience with:

- Application Delivery Controller architecture.
- Reverse proxy functionality.
- Layer 7 HTTP load balancing.
- Round Robin distribution algorithm.
- Frontend and backend configuration.
- Virtual IP and listener configuration.
- Backend HTTP health monitoring.
- Failure detection and backend exclusion.
- Traffic redistribution during backend failure.
- Automatic backend recovery.
- Windows IIS integration with a Linux-based load balancer.
- HAProxy runtime statistics and administrative socket.

## 12. Future Lab Enhancements

The next phase will extend the topology to introduce additional application delivery and security capabilities.

Planned activities:

1. Integrate a Palo Alto Networks firewall into the application delivery topology.
2. Implement network segmentation and traffic security policies.
3. Explore HTTPS termination and TLS certificate configuration.
4. Integrate ModSecurity and OWASP Core Rule Set (CRS) for Web Application Firewall capabilities.
5. Explore HAProxy ACLs and advanced traffic-routing policies.
6. Implement logging, monitoring and troubleshooting.

## 13. Conclusion

This project demonstrates how an open-source platform can provide a practical environment for understanding core Application Delivery Controller concepts.

Starting with basic HTTP load balancing, the lab has evolved into a functional environment demonstrating backend health monitoring, failure detection, traffic failover and automatic recovery.

The exercise reinforces the importance of understanding application availability and the relationship between network infrastructure, application services and security controls.

**The learning continues!**
## 14. Lab Evidence and Screenshots

The following screenshots capture the actual test results obtained during the HAProxy application delivery and high-availability experiments.

### 14.1 Backend Health Monitoring

HAProxy runtime statistics showing the backend health-check results, including server availability and Layer 7 HTTP check status.

![HAProxy Backend Health Checks](images/haproxy-health-checks.png)

### 14.2 Round Robin Load Balancing

Both Windows IIS backend servers are operational. HTTP requests sent through the HAProxy virtual IP are distributed between WebServer1 and WebServer2.

![Round Robin Load Balancing](images/round-robin-both-servers.png)

### 14.3 Backend Failure and Automatic Failover

WebServer1 was deliberately stopped to simulate a backend failure. HAProxy detected the failure and successfully directed all five test requests to the remaining healthy backend, WebServer2.

![HAProxy Automatic Failover](images/failover-webserver1-down.png)

## Phase 3 – Palo Alto Firewall Integration and Security Enforcement

### 1. Lab Objective

Integrated a Palo Alto Networks VM-Series firewall with the existing HAProxy application delivery environment to control and inspect HTTP traffic between the client network and application server network.

### 2. Network Architecture

| Component | IP Address | Role |
|---|---|---|
| Windows Client | 192.168.20.10 | HTTP client |
| Palo Alto ethernet1/1 | 192.168.20.1/24 | Client-side gateway |
| Palo Alto ethernet1/2 | 192.168.10.1/24 | Application-side gateway |
| HAProxy VIP | 192.168.10.100 | Application delivery |
| WebServer 1 | 192.168.10.11 | IIS backend |
| WebServer 2 | 192.168.10.12 | IIS backend |

### 3. Firewall Configuration

Configured the Palo Alto interfaces as Layer 3 interfaces and assigned them to the following security zones:

- CLIENT – 192.168.20.0/24
- APP-SERVERS – 192.168.10.0/24

Created a security policy:

**Allow-Client-To-Proxy**

- Source Zone: CLIENT
- Source Address: 192.168.20.0/24
- Destination Zone: APP-SERVERS
- Destination Address: 192.168.10.100
- Application: web-browsing
- Service: application-default
- Action: Allow
- Logging: Session End

### 4. HAProxy Return Routing

Added a specific route on the HAProxy Ubuntu server to ensure client traffic returns through the Palo Alto firewall without disturbing the existing management default route.

```bash
sudo ip route add 192.168.20.0/24 via 192.168.10.1 dev ens4
```

### 5. Application Delivery Validation

Tested HTTP access from the Windows client:

```powershell
curl.exe http://192.168.10.100
```

Repeated requests confirmed successful round-robin distribution between:

- WebServer 1 – 192.168.10.11
- WebServer 2 – 192.168.10.12

### 6. Firewall Security Enforcement

Conducted two security policy tests:

**Test A – Allow Traffic**

With `Allow-Client-To-Proxy` enabled, HTTP requests successfully traversed the Palo Alto firewall and reached HAProxy.

Palo Alto Traffic Logs confirmed:

- Source: 192.168.20.10
- Destination: 192.168.10.100
- Destination Port: 80
- Application: web-browsing
- Action: allow
- Matching Rule: Allow-Client-To-Proxy

**Test B – Deny Traffic**

Disabled the allow policy and tested HTTP access again.

The Windows client received connection timeout errors, confirming that application access was blocked.

An explicit deny rule, `DENY-Client-To-Proxy`, was subsequently configured with session-end logging to provide visibility into denied traffic.

### 7. Skills Demonstrated

- Palo Alto Layer 3 interface configuration
- Security zones and interzone traffic control
- Security policy creation and rule evaluation
- Application identification (App-ID)
- Traffic log analysis
- Firewall enforcement and deny testing
- Linux static routing
- HAProxy reverse proxy integration
- HTTP application delivery and round-robin load balancing

### 8. Next Planned Enhancements

- HTTPS termination and TLS certificate configuration on HAProxy
- Palo Alto security profiles and threat prevention
- Advanced HAProxy load-balancing and persistence
- Enhanced application traffic monitoring

### Phase 4: HTTPS / SSL-TLS Termination

Implemented HTTPS termination on HAProxy using a self-signed SSL certificate.

**Configuration and validation:**
- Generated an RSA 2048-bit self-signed certificate.
- Combined certificate and private key into a PEM file.
- Configured HTTPS frontend on TCP port 443.
- Preserved the existing HTTP frontend on TCP port 80.
- Validated HAProxy configuration and service status.
- Verified HTTPS connectivity from the Windows client.
- Confirmed round-robin distribution across both IIS backend servers.
- Troubleshot and restored the HAProxy return route through the Palo Alto firewall.

**Result:** Successful HTTPS access with HTTP 200 responses and load balancing across both backend web servers.

**Evidence:** See the screenshots in the `screenshots` directory.


### Phase 5: HTTP-to-HTTPS Redirection

**Objective:** Enforce secure client access by automatically redirecting HTTP requests to HTTPS.

**Implementation:**

Updated the HAProxy HTTP frontend configuration to redirect incoming HTTP requests on TCP port 80 to HTTPS on TCP port 443.

```haproxy
frontend web_frontend
    bind 192.168.10.100:80
    redirect scheme https code 301
```

The existing HTTPS frontend continues to handle encrypted client connections and forwards requests to the IIS backend pool.

**Validation and testing:**

- Validated the HAProxy configuration successfully.
- Restarted HAProxy and confirmed the service was active.
- Tested HTTP access using Windows `curl`.
- Verified the HTTP response code `301 Moved Permanently`.
- Confirmed the `Location` header pointed to `https://192.168.10.100/`.
- Tested using a web browser and confirmed automatic redirection from HTTP to HTTPS.
- Verified the application remained accessible through the HTTPS frontend.

**Expected result:**

HTTP requests are automatically redirected to HTTPS, ensuring clients access the application through the encrypted frontend.

**Technical concepts demonstrated:**
- HTTP 301 permanent redirection.
- HTTPS enforcement.
- HAProxy frontend configuration.
- TLS termination.
- Application delivery security.

**Evidence:** See screenshots 04–06 in the `screenshots` directory.


# HAProxy HTTPS Frontend & Backend TLS Verification

## 1. Overview

This lab extends the HAProxy Application Delivery environment by introducing HTTPS communication between the client, HAProxy load balancer and backend IIS web servers.

The objective was to demonstrate secure application delivery using TLS encryption on both sides of HAProxy, including backend certificate validation.

The implementation covers:

- HTTPS access through the HAProxy virtual IP.
- TLS communication between HAProxy and backend IIS servers.
- Backend server certificate validation.
- SNI and hostname verification.
- HTTPS health checks.
- Round-robin load balancing over HTTPS.

## 2. Lab Topology

| Component | IP Address | Role |
|---|---|---|
| Windows Client | 192.168.20.10 | HTTPS client |
| Palo Alto Firewall | 192.168.20.1 / 192.168.10.1 | Traffic security and segmentation |
| HAProxy | 192.168.10.100 | HTTPS frontend and load balancer |
| WebServer1 | 192.168.10.11 | IIS backend |
| WebServer2 | 192.168.10.12 | IIS backend |

**Application delivery flow:**

`Windows Client → Palo Alto Firewall → HAProxy HTTPS VIP → IIS Backend Servers`

## 3. Backend Certificate Preparation

The IIS backend certificates were exported from the Windows web servers and transferred to the Ubuntu HAProxy server.

The certificates were placed in the backend certificate directory for use during TLS verification.

The certificate details were inspected using OpenSSL to confirm:

- Certificate subject and issuer.
- Certificate validity period.
- SHA-256 fingerprint.
- Subject Alternative Name (SAN).
- DNS hostname associated with each certificate.

## 4. Certificate Validation

OpenSSL was used to inspect the exported backend certificates.

Example commands:

```bash
openssl x509 -in WebServer1-Cert.cer -inform DER -noout -subject -issuer

openssl x509 -in WebServer2-Cert.cer -inform DER -noout -subject -issuer
```

Additional certificate information:

```bash
openssl x509 -in WebServer1-Cert.cer -inform DER -noout -fingerprint -sha256 -dates -ext subjectAltName
```

The same validation was performed for WebServer2.

The certificate information confirmed the expected DNS identities and validity periods.

## 5. HAProxy Backend TLS Configuration

The HAProxy backend configuration was updated to establish encrypted connections to both IIS servers.

The configuration includes:

- SSL communication to backend servers on TCP port 443.
- Certificate verification using the configured CA certificate files.
- Hostname verification.
- SNI configuration.
- HTTP health checks.

The backend configuration follows this structure:

```haproxy
backend web_servers
    balance roundrobin
    option httpchk GET /

    server web1 192.168.10.11:443 ssl verify required \
        ca-file /etc/haproxy/certs/backend-ca/WEB1.pem \
        verifyhost WEB1 sni str(WEB1) check

    server web2 192.168.10.12:443 ssl verify required \
        ca-file /etc/haproxy/certs/backend-ca/WEB2.pem \
        verifyhost WIN-UP2GAPKSGG0 sni str(WIN-UP2GAPKSGG0) check
```

**Note:** The hostname used for each backend must match the identity presented by its certificate. The configuration above documents the hostname identities used in this lab.

## 6. Configuration Validation and Service Status

Before applying the configuration, HAProxy syntax was validated:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

The configuration passed validation.

The HAProxy service was restarted and confirmed active and running:

```bash
sudo systemctl restart haproxy

sudo systemctl status haproxy
```

## 7. Backend Health Verification

The HAProxy statistics socket was used to inspect backend server status:

```bash
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock
```

The backend health checks confirmed:

- WebServer1: UP
- WebServer2: UP
- Layer 7 health checks passed.
- HTTP health-check responses returned successfully.

This confirmed that HAProxy could establish and validate HTTPS connections to both backend IIS servers.

## 8. HTTPS Application Testing

HTTPS connectivity was tested from the client using the HAProxy virtual IP:

```powershell
curl.exe -sk https://192.168.10.100/
```

The response confirmed successful application delivery through the HTTPS frontend.

Repeated HTTPS requests were then used to observe backend distribution.

Both IIS servers returned their respective application responses through the HAProxy virtual IP.

## 9. Key Learning Outcomes

This exercise provided practical experience with:

1. HTTPS application delivery using HAProxy.
2. TLS encryption between HAProxy and backend web servers.
3. Backend certificate verification.
4. Certificate subject and SAN inspection using OpenSSL.
5. SNI and hostname verification.
6. HTTPS health checks and backend availability monitoring.
7. Round-robin load balancing over HTTPS.
8. Configuration validation and HAProxy service troubleshooting.

## 10. Conclusion

The lab successfully demonstrated HTTPS-based application delivery through HAProxy, with encrypted connections to both backend IIS servers and certificate verification enabled.

Both backend servers passed their Layer 7 health checks and successfully served HTTPS requests through the HAProxy virtual IP.

This exercise builds on the earlier HTTP load-balancing, backend health-check, failover and Palo Alto firewall integration phases.

It provides a practical foundation for understanding reverse proxies, TLS termination, backend TLS re-encryption and secure enterprise application delivery.

---

**Environment:** PNETLab | Ubuntu 22.04 | HAProxy 2.4.30 | Windows Server IIS | Palo Alto VM-Series
---

**Technologies:** HAProxy | Ubuntu 22.04 | Windows Server | IIS | PNETLab | HTTP | Round Robin | Layer 7 Health Checks | High Availability


