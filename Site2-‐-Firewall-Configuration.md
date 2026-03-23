# Runbook — Site 2 Firewall Configuration (pfSense)

---

## 🚧 Remaining Work / To Be Implemented

The current configuration is functional but still relies on **static IP addressing** and lacks some advanced networking features.

The following components remain to be implemented:

### DHCP Server

- Currently, all virtual machines are configured with **static IP addresses**
- A DHCP server should be configured on pfSense for:
  - VLAN10 (DMZ)
  - VLAN20 (Monitoring)
- This will allow:
  - Automatic IP assignment
  - Easier scaling of infrastructure
  - Centralized network management

---

### VPN Configuration

- A VPN (e.g., OpenVPN or WireGuard) must be configured to:
  - Securely access internal networks from outside
  - Replace direct WAN exposure for administration
- Use case:
  - Admin connects via VPN → accesses bastion / monitoring
- This improves:
  - Security posture
  - Access control

---
## Objective

Configure a **pfSense firewall** on **Site 2 (cloud)** to:

- Expose a **public WAN interface**
- Segment the network using **VLANs (logical segmentation)**
- Implement a **DMZ**
- Provide **internal DNS resolution**
- Restrict traffic to only required services (HTTP/HTTPS)

---

## 🏗️ Target Architecture

- 1 pfSense VM (Proxmox)
- 2 network interfaces:
  - `vtnet0` → WAN (vmbr0)
  - `vtnet1` → LAN trunk (vmbr137)
- VLANs configured on LAN interface:
  - VLAN 10 → **DMZ**
  - VLAN 20 → **Monitoring / IPAM**

⚠️ Note: In this environment, VLAN tagging is logically handled by pfSense.  
Proxmox bridges are not VLAN-aware, so segmentation is enforced at firewall level.

---

## 1. Create pfSense VM (Proxmox)

### Minimum specs

- 2 vCPU
- 2 GB RAM
- 2 network interfaces:
  - WAN → `vmbr0`
  - LAN → `vmbr137`
- pfSense ISO

---

## 2. Configure Interfaces

### WAN (`vtnet0`)

- Type: Static IPv4 (provided by infrastructure)
- Subnet mask: `255.255.255.0`
- Gateway: `<public-ip>.254`

---

### LAN (`vtnet1`)

- Type: Static IPv4
- IP address: `192.168.1.254/24`

---

## 🧩 3. Create VLANs

Navigate to:  
`Interfaces > Assignments > VLANs`

Create:

| VLAN ID | Parent Interface | Description              |
|--------|------------------|--------------------------|
| 10     | vtnet1 (LAN)     | DMZ                      |
| 20     | vtnet1 (LAN)     | Monitoring / IPAM        |

---

## 4. Assign VLAN Interfaces

Navigate to:  
`Interfaces > Assignments`

- Add VLAN 10 → assign (OPT1)
- Add VLAN 20 → assign (OPT2)

---

## 5. Configure VLAN Interfaces

### VLAN 10 (OPT1 — DMZ)

- Enable interface
- Static IPv4: `192.168.10.1/24`
- No upstream gateway

---

### VLAN 20 (OPT2 — Monitoring)

- Enable interface
- Static IPv4: `192.168.20.1/24`
- No upstream gateway

---

## 6. Configure Virtual Machines

### Bastion (DMZ)

- Bridge: `vmbr137`
- IP: `192.168.10.10/24`
- Gateway: `192.168.10.1`

---

### Monitoring VM

- Bridge: `vmbr137`
- IP: `192.168.20.10/24`
- Gateway: `192.168.20.1`

---

## 7. Configure Firewall Rules

### WAN Rules

Navigate to:  
`Firewall > Rules > WAN`

| Action | Protocol | Source | Destination | Port |
|--------|----------|--------|-------------|------|
| Pass   | TCP      | any    | WAN address | 80   |
| Pass   | TCP      | any    | WAN address | 443  |

---

### VLAN 10 (OPT1 — DMZ)

| Action | Source        | Destination   | Protocol | Description |
|--------|--------------|--------------|----------|------------|
| Pass   | VLAN10 net   | any          | any      | Allow DMZ → Internet |
| Pass   | VLAN10 net   | VLAN20 net   | TCP 22   | SSH to Monitoring |
| Block  | VLAN10 net   | VLAN20 net   | any      | Block other traffic |

---

### VLAN 20 (OPT2 — Monitoring)

| Action | Source        | Destination   | Protocol | Description |
|--------|--------------|--------------|----------|------------|
| Pass   | VLAN20 net   | any          | TCP 80/443 | Internet access |
| Block  | VLAN20 net   | VLAN10 net   | any      | Block access to DMZ |

---

## 8. Configure DNS Resolver

Navigate to:  
`Services > DNS Resolver`

Enable:

- Register DHCP leases
- Register DHCP static mappings
- Register OpenVPN clients

---

## 9. Configure Host Overrides (Internal DNS)

Navigate to:  
`Services > DNS Resolver > Host Overrides`

Add:

| Host     | Domain           | IP Address       | Description            |
|----------|------------------|------------------|------------------------|
| bastion  | site2.internal   | 192.168.10.10    | Bastion VM             |
| monitor  | site2.internal   | 192.168.20.10    | Monitoring VM          |
| firewall | site2.internal   | 192.168.1.254    | pfSense Firewall       |

---

## 10. Security Best Practices

- Disable WebConfigurator access from WAN after setup
- Use a bastion host for administrative access
- Apply least privilege between VLANs
- Avoid exposing monitoring services externally

---

## ✅ Validation Checklist

- [ ] WAN reachable from internet
- [ ] pfSense accessible via LAN
- [ ] Bastion can reach pfSense (`192.168.10.1`)
- [ ] Bastion can reach Monitoring (`192.168.20.10`)
- [ ] Monitoring cannot access DMZ
- [ ] Internet access works from both VLANs
- [ ] DNS resolution works internally
- [ ] Firewall rules enforced correctly

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense
- In this environment, Proxmox bridges are not VLAN-aware
- VLAN tagging behavior may differ in production environments

---