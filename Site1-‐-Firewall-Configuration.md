# Runbook — Site 1 Firewall Configuration (pfSense)

## Objective

Configure a **pfSense firewall** on **Site 1 (internal)** to:

- Segment the network using **VLANs (logical segmentation)**
- Provide **internal DNS resolution**
- Restrict traffic to only required services
- Forward DNS queries for `site2.internal` through the VPN tunnel
- Act as **DHCP server** for each VLAN

---

## 🏗️ Target Architecture

- 1 pfSense VM (Proxmox) — `S1-FW`
- 1 network interface:
  - `vtnet0` → WAN (vmbr0)
  - `vtnet0` (trunk) → VLAN parent for LAN segmentation
- VLANs configured on LAN interface:
  - VLAN 10 → **SERVERS** (App Server)
  - VLAN 20 → **DATABASE** (DB Server)

⚠️ Note: In this environment, VLAN tagging is logically handled by pfSense.  
Proxmox bridges are not VLAN-aware, so segmentation is enforced at firewall level.

---

## 1. VLAN Configuration

Navigate to:  
`Interfaces > Assignments > VLANs`

Create:

| VLAN ID | Parent Interface | Description |
|---------|------------------|-------------|
| 10      | vtnet0 (LAN)     | SERVERS     |
| 20      | vtnet0 (LAN)     | DATABASE    |

Then navigate to `Interfaces > Assignments` and assign:

- VLAN 10 → OPT1
- VLAN 20 → OPT2

---

## 2. Configure VLAN Interfaces

### OPT1 (VLAN 10 — SERVERS)

- Enable interface ✓
- Static IPv4: `10.0.10.254/24`
- No upstream gateway

### OPT2 (VLAN 20 — DATABASE)

- Enable interface ✓
- Static IPv4: `10.0.20.254/24`
- No upstream gateway

---

## 3. Configure Virtual Machines

### App Server (S1-APP)

- Bridge: Proxmox LAN bridge
- IP: `10.0.10.1/24`
- Gateway: `10.0.10.254`

### Database Server (S1-DB)

- Bridge: Proxmox LAN bridge
- IP: `10.0.20.1/24`
- Gateway: `10.0.20.254`

---

## 4. Configure VLAN Interfaces on Guest VMs (Ubuntu)

> ⚠️ In this environment, Proxmox bridges are not VLAN-aware.
> VLAN tagging is handled by pfSense on the firewall side, but guest VMs
> connected to the trunk bridge must also create VLAN sub-interfaces to
> properly send and receive tagged frames.

### Persistent configuration (Netplan — Ubuntu 24.04)

**App Server — S1-APP (VLAN 10):**

Edit `/etc/netplan/00-installer-config.yaml`:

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
      addresses:
        - 10.0.10.1/24
      nameservers:
        addresses:
          - 10.0.10.254
          - 8.8.8.8
        search:
          - site1.internal
      routes:
        - to: default
          via: 10.0.10.254
```

**Database Server — S1-DB (VLAN 20):**

Edit `/etc/netplan/50-cloud-init.yaml`:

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
      addresses:
        - 10.0.20.1/24
      nameservers:
        addresses:
          - 10.0.20.254
          - 8.8.8.8
        search:
          - site1.internal
      routes:
        - to: default
          via: 10.0.20.254
```

Apply with:
```bash
sudo netplan apply
```

---

### Configure systemd-resolved

Edit `/etc/systemd/resolved.conf` on each VM:

**App Server (VLAN 10):**
```ini
[Resolve]
DNS=10.0.10.254
FallbackDNS=8.8.8.8
```

**Database Server (VLAN 20):**
```ini
[Resolve]
DNS=10.0.20.254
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
- pfSense must be in `DNS=` **first** in both Netplan and `resolved.conf` for internal DNS to work
- After applying, verify with `ip a` that the sub-interface is UP and has the correct IP
- Verify routing with `ip route` — default gateway must point to pfSense

---

## 5. Firewall Rules

### LAN Rules

Navigate to: `Firewall > Rules > LAN`

| Action | Protocol | Source | Destination | Port | Description |
|--------|----------|--------|-------------|------|-------------|
| Pass   | TCP/UDP  | 10.0.10.0/24 | This Firewall | 53 | Allow DNS queries to pfSense |
| Pass   | TCP      | 10.0.10.0/24 | 10.0.20.0/24 | 5432 | Allow App to DB PostgreSQL |
| Pass   | IPv4 *   | LAN subnets  | * | * | Default allow LAN to any |

---

### OPT1 Rules (VLAN 10 — SERVERS)

Navigate to: `Firewall > Rules > OPT1`

| Action | Protocol | Source | Destination | Port | Description |
|--------|----------|--------|-------------|------|-------------|
| Pass   | TCP/UDP  | 10.0.10.0/24 | This Firewall | 53 | Allow DNS to pfSense |
| Pass   | IPv4 ICMP | OPT1 subnets | This Firewall | * | Allow ICMP to pfSense |
| Pass   | IPv4 *   | OPT1 subnets | * | * | Allow all outbound |
| Pass   | TCP      | 10.0.20.0/24 | 10.0.10.0/24 | 5432 | Allow DB responses to App |

---

### OPT2 Rules (VLAN 20 — DATABASE)

Navigate to: `Firewall > Rules > OPT2`

| Action | Protocol | Source | Destination | Port | Description |
|--------|----------|--------|-------------|------|-------------|
| Pass   | TCP/UDP  | 10.0.20.0/24 | This Firewall | 53 | Allow DNS to pfSense |
| Pass   | TCP      | 10.0.10.0/24 | 10.0.20.0/24 | 5432 | Allow App to DB PostgreSQL |
| Pass   | IPv4 *   | OPT2 subnets | * | * | Allow all outbound |
| Pass   | IPv4 ICMP | OPT2 subnets | This Firewall | * | Allow ICMP to pfSense |

---

### OpenVPN Rules

Navigate to: `Firewall > Rules > OpenVPN`

| Action | Protocol | Source | Destination | Port | Description |
|--------|----------|--------|-------------|------|-------------|
| Pass   | TCP/UDP  | * | * | * | Allow Site2 traffic |

---

## 6. DHCP Server Configuration

### Overview

pfSense is configured as the DHCP server for each VLAN interface.  
All existing machines use static IP assignments configured directly on the hosts — the DHCP pool is reserved for temporary or future devices.

> **Note:** Kea DHCP backend is used (ISC DHCP has reached end-of-life).

---

### DHCP Scopes

| VLAN | Interface | Network | Gateway | DNS Server | DHCP Range |
|------|-----------|---------|---------|------------|------------|
| VLAN 10 (SERVERS) | OPT1 | 10.0.10.0/24 | 10.0.10.254 | 10.0.10.254 | 10.0.10.100 – 10.0.10.200 |
| VLAN 20 (DATABASE) | OPT2 | 10.0.20.0/24 | 10.0.20.254 | 10.0.20.254 | 10.0.20.100 – 10.0.20.200 |

> IPs below `.100` are reserved for static host assignments.  
> Example: S1-APP `10.0.10.1`, S1-DB `10.0.20.1`, pfSense OPT1 `10.0.10.254`, pfSense OPT2 `10.0.20.254`

---

### Configuration Steps

1. Navigate to **Services → DHCP Server**
2. Select OPT1, check **Enable DHCP server on this interface**
3. Set range: `10.0.10.100` → `10.0.10.200`
4. Set DNS Server: `10.0.10.254`
5. Set Gateway: `10.0.10.254`
6. Set Domain Name: `site1.internal`
7. Save, then repeat for OPT2 with corresponding values

---

### Static Mappings

No static DHCP mappings are configured. All hosts have their IP addresses assigned statically at the OS level via Netplan, outside of DHCP scope.

---

### Notes

- No lease time customization applied (pfSense default: 7200s)
- Kea DHCP backend used in place of the deprecated ISC DHCP
- Domain Search List left empty

---

## 7. DNS Resolver Configuration

Navigate to: `Services > DNS Resolver`

### General Settings

| Option | Value |
|--------|-------|
| Enable DNS Resolver | ✓ |
| Network Interfaces | All |
| Outgoing Network Interfaces | All |
| DNSSEC | ✓ |
| Register DHCP leases | ✓ |
| Register DHCP static mappings | ✓ |
| DNS Query Forwarding (Forwarding Mode) | ✗ (disabled) |

> ⚠️ Forwarding Mode must remain **disabled** to allow Domain Overrides to function correctly with the VPN tunnel.

---

### Host Overrides

Navigate to: `Services > DNS Resolver > Host Overrides`

| Host | Domain | IP Address | Description |
|------|--------|------------|-------------|
| app | site1.internal | 10.0.10.1 | App Server |
| db | site1.internal | 10.0.20.1 | Database Server |
| firewall | site1.internal | 10.0.10.254 | pfSense S1-FW |

---

### Domain Overrides

Navigate to: `Services > DNS Resolver > Domain Overrides`

| Domain | IP | Description |
|--------|----|-------------|
| site2.internal | 172.16.0.1 | Forward Site 2 queries to S2-FW via VPN tunnel |

> This pre-configures cross-site DNS resolution for when the VPN tunnel is operational.  
> `172.16.0.1` is the VPN tunnel IP of S2-FW.

---

### Validation

**From S1-APP:**
```bash
ping -c 2 app.site1.internal      # Self — DNS resolution test
ping -c 2 db.site1.internal       # DB Server — inter-VLAN DNS test
ping -c 2 firewall.site1.internal # pfSense — DNS resolution test
ping -c 2 google.com              # Internet access test
```

**From S1-DB:**
```bash
ping -c 2 db.site1.internal       # Self — DNS resolution test
ping -c 2 firewall.site1.internal # pfSense — DNS resolution test
ping -c 2 google.com              # Internet access test
```

---

## ✅ Validation Checklist

- [ ] WAN reachable from internet
- [ ] pfSense accessible via WebGUI
- [ ] S1-APP can reach pfSense (`10.0.10.254`)
- [ ] S1-DB can reach pfSense (`10.0.20.254`)
- [ ] S1-APP can reach S1-DB on port 5432
- [ ] Internet access works from both VLANs
- [ ] DNS resolution works internally (`firewall.site1.internal`, `app.site1.internal`, `db.site1.internal`)
- [ ] DHCP server active on OPT1 and OPT2
- [ ] VPN tunnel established with Site 2
- [ ] DNS forwarding to `site2.internal` operational via VPN

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense
- In this environment, Proxmox bridges are not VLAN-aware
- VLAN tagging behavior may differ in production environments
- Forwarding Mode is disabled on S1-FW to ensure Domain Override for `site2.internal` works correctly
- If a VM interface shows `NO-CARRIER` after config changes, a full reboot via Proxmox resolves it
