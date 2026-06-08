# Network Architecture

## Addressing Overview

The infrastructure is segmented using VLANs on both sites.
Each VLAN has its own gateway interface on pfSense.

[Open original diagram format](https://drive.google.com/file/d/1119HAxnBc6-WvZoBgFGuCiQzV4mQnV9I/view?usp=sharing)

![Network Architecture Diagram](https://github.com/user-attachments/assets/ff35ba0b-0b61-4a99-be6d-2655c9d47b71)

---

## Site 1 – Internal (On-Premises)

**Purpose:** Host internal business workloads.
**Exposure:** No direct WAN access.

### VLAN Segmentation

| VLAN    | Role                | Subnet         | Gateway (pfSense) |
| ------- | ------------------- | -------------- | ----------------- |
| VLAN 10 | Application Servers | `10.0.10.0/24` | `10.0.10.1`       |
| VLAN 20 | Database Servers    | `10.0.20.0/24` | `10.0.20.1`       |

### Characteristics

* Fully isolated from WAN
* No public DMZ
* Inter-site communication only via VPN
* Host-based firewalls (nftables) enforced on each VM
* Default policy: **deny-by-default**

---

## Site 2 – Remote / Cloud

**Purpose:** Security, access control, and observability layer.

### VLAN Segmentation

| VLAN      | Role                 | Subnet             | Gateway (pfSense) |
| --------- | -------------------- | ------------------ | ----------------- |
| VLAN 10   | Bastion Network      | `192.168.10.0/24`  | `192.168.10.1`    |
| VLAN 20   | Monitoring / Ops     | `192.168.20.0/24`  | `192.168.20.1`    |
| VPN Admin | Remote Admin Clients | `192.168.100.0/24` | `192.168.100.1`   |

### Characteristics

* Only site exposed to WAN (pfSense only)
* Bastion is the single administrative entry point
* Monitoring stack isolated in dedicated VLAN — runs [JUNKyard](https://github.com/mr-andrej/junkyard) for centralized log aggregation
* No business applications hosted here

---

## Site-to-Site VPN Tunnel

The VPN is configured in **routed mode** using a dedicated point-to-point subnet.

| Purpose        | Subnet          |
| -------------- | --------------- |
| Tunnel Network | `172.16.0.0/30` |
| Site 2 pfSense | `172.16.0.1`    |
| Site 1 pfSense | `172.16.0.2`    |

### Notes

* `/30` provides exactly two usable IPs
* Used exclusively for routing between firewalls
* No services hosted on this network
* No lateral traffic allowed outside defined routes

---

# VPN Architecture – OpenVPN

## Topology

* Hub-and-spoke model
* Site 2 acts as VPN hub
* Site 1 connects as routed remote site
* OpenVPN terminated on pfSense (Site 2)

---

## Routed Subnets

### From Site 2 to Site 1

* `10.0.10.0/24` (Application VLAN)
* `10.0.20.0/24` (Database VLAN)

### From Site 1 to Site 2

* `192.168.10.0/24` (Bastion VLAN)
* `192.168.20.0/24` (Monitoring VLAN)

### Admin VPN Clients

* `192.168.100.0/24`
* Access restricted to Bastion only
* No direct routing to Site 1 allowed

---

# Traffic Flow Explanation

## Administrative Access Flow

```
Admin (VPN 192.168.100.X)
    ↓
pfSense Site 2
    ↓
Bastion (192.168.10.50)
    ↓
VPN Tunnel (172.16.0.1 → 172.16.0.2)
    ↓
Application (10.0.10.10)
or
Database (10.0.20.10)
```

### Security Properties

* No direct Admin → Site 1 access
* Bastion mandatory hop
* Logged SSH sessions
* Enforced via firewall rules

---

## Application → Database Flow (Internal Only)

```
App Server (10.0.10.10)
    ↓
Database Server (10.0.20.10)
```

Allowed:

* TCP 5432 (PostgreSQL)

Denied:

* Any other cross-VLAN traffic unless explicitly allowed

---

## Log Aggregation Flow (All VMs → JUNKyard)

```
S1-APP (10.0.10.1)      ──TCP 5514──┐
S1-DB  (10.0.20.1)      ──TCP 5514──┤
S1-FW  (172.16.0.2)     ──UDP 5514──┤──▶ JUNKyard @ S2-MT (192.168.20.1:5514)
S2-FW  (192.168.20.254) ──UDP 5514──┤
S2-JS  (192.168.10.10)  ──TCP 5514──┘
```

* Web UI accessible at `http://192.168.20.1:8080` (VPN required)
* Full-text search, host/level filtering, 30-day retention
* pfSense nodes send via UDP; Linux VMs via TCP (rsyslog)

---

# DNS Forwarding

* pfSense handles DNS forwarding
* Internal `.internal` domains resolved across sites
* No public DNS exposure
* No split-brain DNS configuration

---

# Security Principles Enforced

* **Deny-by-default** at firewall and VM level
* **Strict VLAN segmentation**
* **No direct WAN exposure of internal services**
* **Least privilege routing**
* **Controlled administrative access**
* **Emergency kill-switch capability**
* **Centralized logging and observability** via [JUNKyard](https://github.com/mr-andrej/junkyard) (lightweight Go-based log aggregation, replaces Elasticsearch/Grafana/Kibana)

---

# Scalability Considerations

This architecture supports horizontal scaling:

* New sites can reuse:

  * `/24 per VLAN`
  * `/30 per tunnel`
* Hub-and-spoke VPN model remains unchanged
* No re-architecture required
* IP scheme remains consistent and extensible
