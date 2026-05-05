# Runbook — Site 2 Firewall Configuration (pfSense)

## 🚧 Remaining Work / To Be Implemented

The current configuration is functional but still relies on **static IP addressing** and lacks some advanced networking features.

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

| VLAN ID | Parent Interface | Description       |
|---------|------------------|-------------------|
| 10      | vtnet1 (LAN)     | DMZ               |
| 20      | vtnet1 (LAN)     | Monitoring / IPAM |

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
- Static IPv4: `192.168.20.254/24`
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
- IP: `192.168.20.1/24`
- Gateway: `192.168.20.254`

---

## 6.1 Configure VLAN Interfaces on Guest VMs (Ubuntu)

> ⚠️ In this environment, Proxmox bridges are not VLAN-aware.
> VLAN tagging is handled by pfSense on the firewall side, but guest VMs
> connected to the trunk bridge (`vmbr137`) must also create VLAN
> sub-interfaces to properly send and receive tagged frames.

Since `vmbr137` operates as a trunk, all frames arriving on the VM's
`enp6s18` interface are VLAN-tagged. Without a sub-interface, Linux
ignores these tagged frames entirely. Creating `enp6s18.10` or
`enp6s18.20` tells the kernel to handle only frames with the matching
VLAN tag.

---

### Persistent configuration (Netplan — Ubuntu 24.04)

Edit `/etc/netplan/50-cloud-init.yaml`:

**DMZ VM / Bastion (VLAN 10):**
```yaml
network:
  version: 2
  ethernets:
    enp6s18:
      dhcp4: false
  vlans:
    enp6s18.10:
      id: 10
      link: enp6s18
      addresses: [192.168.10.10/24]
      nameservers:
        addresses: [192.168.10.1, 8.8.8.8]
        search: [site2.internal]
      routes:
        - to: default
          via: 192.168.10.1
```

**Monitoring VM (VLAN 20):**
```yaml
network:
  version: 2
  ethernets:
    enp6s18:
      dhcp4: false
  vlans:
    enp6s18.20:
      id: 20
      link: enp6s18
      addresses: [192.168.20.1/24]
      nameservers:
        addresses: [192.168.20.254, 8.8.8.8]
        search: [site2.internal]
      routes:
        - to: default
          via: 192.168.20.254
```

Apply with:
```bash
sudo netplan apply
```

---

### Configure systemd-resolved

Edit `/etc/systemd/resolved.conf` and set the DNS server to the pfSense interface IP:

**DMZ VM (VLAN 10):**
```ini
[Resolve]
DNS=192.168.10.1
FallbackDNS=8.8.8.8
```

**Monitoring VM (VLAN 20):**
```ini
[Resolve]
DNS=192.168.20.254
FallbackDNS=8.8.8.8
```

Apply with:
```bash
sudo systemctl restart systemd-resolved
```

Verify with:
```bash
resolvectl status
```

> The `Current DNS Server` for the VLAN sub-interface must point to the pfSense gateway, not `8.8.8.8`.

---

### Important notes

- Do **not** assign an IP directly on `enp6s18` — leave it without an address, just up
- The pfSense OPT2 interface (VLAN 20) uses `192.168.20.254`, the Monitoring VM uses `192.168.20.1`
- pfSense must be in `DNS=` **first** in both Netplan and `resolved.conf` for internal DNS to work
- After applying, verify with `ip a` that the sub-interface is UP and has the correct IP
- Verify routing with `ip route` — default gateway must point to pfSense

---

### Validation

**From the Bastion VM (VLAN 10):**
```bash
ping firewall.site2.internal   # pfSense — DNS resolution test
ping bastion.site2.internal    # self — loopback DNS test
ping ops.site2.internal        # Monitoring VM — inter-VLAN (blocked by firewall, DNS should still resolve)
ping google.com                # Internet access test
```

**From the Monitoring VM (VLAN 20):**
```bash
ping firewall.site2.internal   # pfSense — DNS resolution test
ping ops.site2.internal        # self — loopback DNS test
ping bastion.site2.internal    # Bastion VM — inter-VLAN (blocked by firewall, DNS should still resolve)
ping google.com                # Internet access test
```

> 0% packet loss on inter-VLAN pings is not expected — firewall rules enforce zone separation.
> DNS resolution succeeding (name resolves to correct IP) is the validation criterion.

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

Navigate to:  
`Firewall > Rules > OPT1`

| Action | Protocol    | Source        | Destination   | Port | Description          |
|--------|-------------|---------------|---------------|------|----------------------|
| Pass   | TCP/UDP     | OPT1 subnets  | *             | 53   | Allow DNS queries    |
| Pass   | TCP         | OPT1 subnets  | OPT2 subnets  | 22   | SSH to Monitoring    |
| Block  | TCP         | OPT1 subnets  | OPT2 subnets  | *    | Block other to VLAN20|
| Pass   | TCP         | OPT1 subnets  | *             | *    | Allow DMZ → Internet |

> ⚠️ Use `OPT1 subnets` as source, not `OPT1 address` — the latter refers only to the pfSense interface IP, not the whole subnet.

---

### VLAN 20 (OPT2 — Monitoring)

Navigate to:  
`Firewall > Rules > OPT2`

| Action | Protocol    | Source        | Destination   | Port    | Description              |
|--------|-------------|---------------|---------------|---------|--------------------------|
| Pass   | TCP/UDP     | OPT2 subnets  | *             | 53      | Allow DNS queries        |
| Pass   | IPv4 ICMP   | OPT2 subnets  | *             | *       | Allow ICMP               |
| Block  | TCP         | OPT2 subnets  | OPT1 subnets  | *       | Block access to DMZ      |
| Pass   | UDP         | OPT2 subnets  | *             | 53      | Allow DNS (UDP)          |
| Pass   | TCP         | OPT2 subnets  | *             | 80      | Allow HTTP               |
| Pass   | TCP         | OPT2 subnets  | *             | 443     | Allow HTTPS              |
| Pass   | IPv4 ICMP   | *             | This Firewall | *       | Allow ICMP to pfSense    |

> ⚠️ Use `OPT2 subnets` as source, not `OPT2 address`.

---

## 8. Configure DNS Resolver

Navigate to:  
`Services > DNS Resolver`

Enable:

- Register DHCP leases
- Register DHCP static mappings
- Register OpenVPN clients
- **Enable Forwarding Mode** (under DNS Query Forwarding)

Upstream DNS servers are configured in **System → General Setup → DNS Servers** (e.g. `8.8.8.8`).

---

## 9. Configure Host Overrides (Internal DNS)

Navigate to:  
`Services > DNS Resolver > Host Overrides`

| Host     | Domain         | IP Address    | Description       |
|----------|----------------|---------------|-------------------|
| bastion  | site2.internal | 192.168.10.10 | Bastion VM        |
| ops      | site2.internal | 192.168.20.1  | Monitoring VM     |
| firewall | site2.internal | 192.168.1.254 | pfSense Firewall  |

> Format: `<host>.<domain>` — e.g. `bastion.site2.internal`, `firewall.site2.internal`

---

## 10. Security Best Practices

- Disable WebConfigurator access from WAN after setup
- Use a bastion host for administrative access
- Apply least privilege between VLANs
- Avoid exposing monitoring services externally

---

## 11. DHCP Server Configuration

### Overview

pfSense is configured as the DHCP server for each VLAN interface.
All existing machines use static IP assignments configured directly on the hosts — the DHCP pool is reserved for temporary or future devices.

> **Note:** ISC DHCP has been replaced by **Kea DHCP** (configured via System → Advanced → Networking) as ISC DHCP has reached end-of-life.

---

### DHCP Scopes

| VLAN | Interface | Network | Gateway | DHCP Range |
|------|-----------|---------|---------|------------|
| VLAN 10 (DMZ) | vtnet1.10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.100 – 192.168.10.200 |
| VLAN 20 (Monitoring) | vtnet1.20 | 192.168.20.0/24 | 192.168.20.254 | 192.168.20.100 – 192.168.20.200 |

> IPs below `.100` are reserved for static host assignments.  
> Example: Bastion `192.168.10.10`, Monitoring VM `192.168.20.1`, pfSense OPT2 `192.168.20.254`

---

### Configuration Steps

1. Navigate to **Services → DHCP Server**
2. Select the target VLAN interface (OPT1 or OPT2)
3. Check **Enable DHCP server on this interface**
4. Set the range: `192.168.x.100` → `192.168.x.200`
5. Set **DNS Server** to the pfSense interface IP (gateway)
6. Save and repeat for each VLAN

*Screenshot — VLAN 10 (DMZ) DHCP configuration*  
*Screenshot — VLAN 20 (Monitoring) DHCP configuration*

---

### Static Mappings

No static DHCP mappings are configured. All hosts have their IP addresses assigned statically at the OS level via Netplan, outside of DHCP scope.

---

### Verification

Active leases can be monitored via **Status → DHCP Leases**.

*Screenshot — DHCP Leases*

---

### Notes

- No lease time customization applied (pfSense default: 7200s)
- No DHCP exclusions configured beyond the static range separation
- Kea DHCP backend used in place of the deprecated ISC DHCP
- VLAN 20 gateway is `192.168.20.254` (pfSense OPT2)

---

## ✅ Validation Checklist

- [ ] WAN reachable from internet
- [ ] pfSense accessible via LAN
- [ ] Bastion can reach pfSense (`192.168.10.1`)
- [ ] Bastion can reach Monitoring (`192.168.20.1`)
- [ ] Monitoring cannot access DMZ
- [ ] Internet access works from both VLANs
- [ ] DNS resolution works internally (`firewall.site2.internal`, `bastion.site2.internal`, `ops.site2.internal`)
- [ ] Firewall rules enforced correctly

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense
- In this environment, Proxmox bridges are not VLAN-aware
- VLAN tagging behavior may differ in production environments
- If a VM interface shows `NO-CARRIER` after config changes, a full reboot via Proxmox resolves it