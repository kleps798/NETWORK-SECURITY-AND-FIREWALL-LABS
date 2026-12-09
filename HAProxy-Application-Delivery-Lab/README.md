# HAProxy Application Delivery & Load Balancing Lab

**Platform:** PNETLab  
**Load Balancer:** HAProxy 2.4.30  
**Operating System:** Ubuntu 22.04 LTS  
**Backend Servers:** Windows Server with IIS  
**Load Balancing Algorithm:** Round Robin  
**Application Protocol:** HTTP

---

## 1. Overview

This project explores Application Delivery Controller (ADC) concepts through the deployment of HAProxy as an HTTP reverse proxy and load balancer.

The lab follows my exploration of enterprise application delivery platforms, including F5 BIG-IP and Citrix NetScaler. Licensing limitations presented challenges in extending those environments, prompting me to explore HAProxy as an open-source alternative for practical application delivery learning.

The objective was to deploy a working load-balancing environment, distribute HTTP client requests across multiple backend web servers, and understand the underlying application delivery concepts.

The initial implementation successfully distributes HTTP requests between two Windows Server IIS backends using the Round Robin algorithm.

## 2. Lab Objectives

- Deploy HAProxy on Ubuntu 22.04.
- Configure separate management and application interfaces.
- Configure two Windows Server IIS backend servers.
- Implement HTTP reverse proxy functionality.
- Configure Layer 7 load balancing using Round Robin.
- Verify backend connectivity and HTTP responses.
- Prepare the environment for health monitoring and automatic failover testing.

## 3. Network Architecture

### IP Addressing

| Device | Operating System | Interface / Role | IP Address |
|---|---|---|---|
| Windows Client | Windows | Client | 192.168.10.10 |
| WebServer1 | Windows Server | IIS Backend 1 | 192.168.10.11 |
| WebServer2 | Windows Server | IIS Backend 2 | 192.168.10.12 |
| HAProxy | Ubuntu 22.04 | Management (ens3) | 192.168.56.205 |
| HAProxy | Ubuntu 22.04 | Application (ens4) | 192.168.10.100 |

**Application VIP:** 192.168.10.100:80

**Management Gateway:** 192.168.56.2

The HAProxy server uses two network interfaces:

- `ens3`: Management connectivity through the VMware NAT network.
- `ens4`: Application traffic between the client and backend servers.

The default route is configured through the management interface.

## 4. HAProxy Configuration

The configuration is located at:

`/etc/haproxy/haproxy.cfg`

### Frontend Configuration

The frontend receives HTTP connections on the application VIP.

```haproxy
frontend web_frontend
    bind 192.168.10.100:80
    default_backend web_servers
```

### Backend Configuration

The backend defines the two IIS servers and distributes requests using Round Robin.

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
| `backend` | Defines the group of application servers |
| `balance roundrobin` | Distributes requests sequentially |
| `option httpchk GET /` | Configures HTTP health-check requests |
| `server ... check` | Enables server health checking |

## 5. Configuration Validation

Before starting the service, the HAProxy configuration was validated.

Command:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Result:

```text
Configuration file is valid
```

The HAProxy service was subsequently started and verified.

```bash
sudo systemctl status haproxy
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

Result:

```text
LISTEN 0 4096 192.168.10.100:80 0.0.0.0:*
users:(("haproxy",pid=1075,fd=6))
```

This confirmed that HAProxy was listening on the application VIP using TCP port 80.

## 6. Backend Connectivity Testing

Before configuring load balancing, connectivity between HAProxy and the backend IIS servers was verified.

Commands:

```bash
curl http://192.168.10.11
curl http://192.168.10.12
```

Both backend servers returned their respective IIS web pages successfully.

### Backend Identification

Each IIS server was configured with a unique welcome page:

- WebServer1: `WELCOME TO WEBSERVER 1`
- WebServer2: `WELCOME TO
