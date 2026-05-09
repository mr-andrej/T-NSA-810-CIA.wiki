# Runbook — Site 2 Firewall Configuration (pfSense)

## Objective

Configure a **pfSense firewall** on **Site 2 (cloud)** to:

- Expose a **public WAN interface** with minimal exposure
- Segment the network using **VLANs (logical segmentation)**
- Implement a **DMZ** with a bastion/jump server
- Provide **internal DNS resolution**
- Restrict traffic to only required services following **least privilege**
- Provide **Admin VPN client access** for administrators

---

## 🏗️ Target Architecture

- 1 pfSense VM (Proxmox)
- 2 network interfaces:
  - `vtnet0` → WAN (vmbr0)
  - `vtnet1` → LAN trunk (vmbr137)
- VLANs configured on LAN interface:
  - VLAN 10 → **DMZ** (Bastion / Jump Server)
  - VLAN 20 → **Monitoring / IPAM** (Ansible, Terraform, Vault, Elasticsearch, Grafana)
- Admin VPN client network: `192.168.100.0/24` (OpenVPN server on UDP 1194)
- Site-to-site VPN tunnel: `172.16.0.0/30` (OpenVPN peer-to-peer on UDP 1195)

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

### LAN (`vtnet1`)

- Type: Static IPv4
- IP address: `192.168.1.254/24`

---

## 3. Create VLANs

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

- Enable interface ✓
- Static IPv4: `192.168.10.1/24`
- No upstream gateway

### VLAN 20 (OPT2 — Monitoring)

- Enable interface ✓
- Static IPv4: `192.168.20.254/24`
- No upstream gateway

---

## 6. Configure Virtual Machines

### Bastion (DMZ)

- Bridge: `vmbr137`
- IP: `192.168.10.10/24`
- Gateway: `192.168.10.1`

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

### Configure systemd-resolved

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

### Important notes

- Do **not** assign an IP directly on `enp6s18` — leave it without an address, just up
- The pfSense OPT2 interface (VLAN 20) uses `192.168.20.254`, the Monitoring VM uses `192.168.20.1`
- pfSense must be in `DNS=` **first** in both Netplan and `resolved.conf` for internal DNS to work

---

## 7. Firewall Rules

> ⚠️ All interfaces follow a **least privilege** model: only explicitly required traffic is allowed. A `Block all` rule is placed at the end of every interface to deny anything not matched above.
>
> pfSense is a **stateful firewall** — rules only need to allow the initiating direction of a connection. Return traffic is automatically permitted via the state table.

### Firewall Aliases

Navigate to: `Firewall > Aliases > Ports`

| Name        | Type  | Ports    | Description          |
|-------------|-------|----------|----------------------|
| HTTPS_HTTP  | Port  | 80, 443  | HTTP and HTTPS ports |

---

### WAN Rules

Navigate to: `Firewall > Rules > WAN`

> The WAN interface exposes only the OpenVPN endpoints. No services are directly accessible from the internet.

| # | Action | Protocol | Source        | Destination  | Port | Description                                                  |
|---|--------|----------|---------------|--------------|------|--------------------------------------------------------------|
| 1 | Block  | any      | *             | *            | *    | [EMERGENCY] Kill switch — Block all WAN (disabled by default)|
| 2 | Pass   | UDP      | 5.196.50.51   | WAN address  | 1195 | VPN — Tunnel site-to-site depuis S1-FW                      |
| 3 | Pass   | UDP      | any           | WAN address  | 1194 | VPN — Accès Admin VPN clients (certificat requis)            |
| 4 | Block  | any      | *             | *            | *    | Block — Refus de tout trafic WAN non autorisé                |

> **Bogon networks:** pfSense automatically blocks reserved/unassigned IP ranges via the system-level `Block bogon networks` rule.

---

### LAN Rules

Navigate to: `Firewall > Rules > LAN`

> The LAN interface (`192.168.1.0/24`) only contains pfSense itself. The `Anti-Lockout Rule` is automatically created by pfSense — do not remove it.

| # | Action | Protocol | Source           | Destination   | Port    | Description                                    |
|---|--------|----------|------------------|---------------|---------|------------------------------------------------|
| 1 | Pass   | any      | *                | LAN address   | 443, 80 | Anti-Lockout Rule (system, cannot be removed)  |
| 2 | Pass   | TCP/UDP  | 192.168.1.0/24   | This Firewall | 53      | DNS — Résolution DNS depuis LAN S2 via pfSense |
| 3 | Block  | any      | *                | *             | *       | Block — Refus de tout trafic LAN non autorisé  |

---

### OPT1 Rules (VLAN 10 — DMZ)

Navigate to: `Firewall > Rules > OPT1`

> This interface hosts the Bastion/Jump Server (`192.168.10.10`). It is the only entry point for SSH access to the infrastructure. The bastion can SSH into the Monitoring VLAN and Site 1 VMs via the tunnel.

| # | Action | Protocol | Source            | Destination       | Port        | Description                                            |
|---|--------|----------|-------------------|-------------------|-------------|--------------------------------------------------------|
| 1 | Pass   | TCP/UDP  | 192.168.10.0/24   | any               | 53          | DNS — Résolution DNS bastion via pfSense et externe    |
| 2 | Pass   | TCP      | 192.168.10.0/24   | 192.168.20.0/24   | 22          | SSH — Rebond bastion vers Monitoring S2                |
| 3 | Pass   | TCP      | 192.168.10.0/24   | 10.0.0.0/8        | 22          | SSH — Bastion vers VMs Site 1 via tunnel               |
| 4 | Pass   | TCP      | 192.168.10.0/24   | any               | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système bastion              |
| 5 | Block  | any      | *                 | *                 | *           | Block — Refus de tout trafic DMZ non autorisé          |

> **Rule #3:** Allows the bastion to reach Site 1 VMs via the tunnel. The bastion must have a static route `10.0.0.0/8 via 192.168.10.1` configured at the OS level for this to work.

---

### OPT2 Rules (VLAN 20 — Monitoring)

Navigate to: `Firewall > Rules > OPT2`

> This interface hosts the Monitoring/Ops stack (`192.168.20.1`): Ansible, Terraform, Vault, Elasticsearch, Prometheus, Grafana, NetBox.

| # | Action | Protocol | Source            | Destination    | Port        | Description                                              |
|---|--------|----------|-------------------|----------------|-------------|----------------------------------------------------------|
| 1 | Pass   | TCP/UDP  | 192.168.20.0/24   | any            | 53          | DNS — Résolution DNS Monitoring via pfSense et externe   |
| 2 | Pass   | ICMP     | 192.168.20.0/24   | This Firewall  | *           | ICMP — Ping gateway pour diagnostic                      |
| 3 | Pass   | TCP      | 192.168.20.0/24   | 10.0.0.0/8     | 22          | SSH — Ansible/Terraform vers Site 1 via tunnel           |
| 4 | Pass   | TCP      | 192.168.20.0/24   | any            | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système et outils Monitoring   |
| 5 | Block  | any      | *                 | *              | *           | Block — Refus de tout trafic Monitoring non autorisé     |

---

### OpenVPN Rules

Navigate to: `Firewall > Rules > OpenVPN`

> These rules apply to all traffic arriving through both OpenVPN instances (Admin VPN on 1194 and site-to-site tunnel on 1195).
>
> **Bastion access policy:** Direct SSH from VPN admin clients to internal VMs is explicitly blocked. All SSH must pass through the bastion.
>
> **Rule ordering is critical:** The block rule for direct SSH (#3) must appear **before** the inter-sites allow rule (#5).

| # | Action | Protocol | Source              | Destination       | Port | Description                                              |
|---|--------|----------|---------------------|-------------------|------|----------------------------------------------------------|
| 1 | Pass   | TCP      | 192.168.100.0/24    | This Firewall     | 443  | Admin — Accès webUI pfSense S2 depuis Admin VPN client   |
| 2 | Pass   | TCP      | 172.16.0.0/30       | This Firewall     | 443  | Admin — Accès webUI pfSense S2 depuis tunnel VPN         |
| 3 | Block  | TCP      | 192.168.100.0/24    | 192.168.20.0/24   | 22   | Block — SSH direct depuis Admin VPN vers Monitoring (passer par bastion) |
| 4 | Pass   | TCP      | 192.168.100.0/24    | 192.168.10.0/24   | 22   | SSH — Accès admin VPN vers bastion DMZ                   |
| 5 | Pass   | TCP/UDP  | 10.0.0.0/8          | 192.168.0.0/16    | *    | Inter-sites — Trafic S1 vers réseau S2 via tunnel        |
| 6 | Pass   | TCP      | 192.168.100.0/24    | 10.0.0.0/8        | 443  | Admin — Accès webUI pfSense S1 depuis Admin VPN client   |
| 7 | Block  | any      | *                   | *                 | *    | Block — Refus de tout trafic tunnel non autorisé         |

> **Admin VPN client access to S1 (rule #6):** Requires Hybrid Outbound NAT and specific OpenVPN server configuration — see section 8.

---

## 8. OpenVPN Server Configuration

### Admin VPN Server (UDP 1194)

Navigate to: `VPN > OpenVPN > Servers` — edit the `UDP4/1194` instance.

| Field                | Value                                                                  |
|----------------------|------------------------------------------------------------------------|
| Mode                 | Remote Access (SSL/TLS + User Auth)                                    |
| IPv4 Tunnel Network  | `192.168.100.0/24`                                                     |
| IPv4 Local Networks  | `192.168.1.0/24, 192.168.10.0/24, 192.168.20.0/24, 10.0.0.0/8`       |

> `10.0.0.0/8` is included so the admin client can reach Site 1 through the S2S tunnel.

### Site-to-Site VPN Server (UDP 1195)

Navigate to: `VPN > OpenVPN > Servers` — edit the `UDP4/1195` instance.

| Field                | Value                                                                  |
|----------------------|------------------------------------------------------------------------|
| Mode                 | Peer to Peer (SSL/TLS)                                                 |
| IPv4 Tunnel Network  | `172.16.0.0/30`                                                        |
| IPv4 Local Networks  | `192.168.1.0/24, 192.168.10.0/24, 192.168.20.0/24, 192.168.100.0/24` |
| IPv4 Remote Networks | `10.0.1.0/24, 10.0.10.0/24, 10.0.20.0/24`                            |

> `192.168.100.0/24` must be included in Local Networks so S1-FW learns the return route for Admin VPN client traffic.

---

## 9. Configure DNS Resolver

Navigate to: `Services > DNS Resolver`

### General Settings

| Option                                 | Value        |
|----------------------------------------|--------------|
| Enable DNS Resolver                    | ✓            |
| Network Interfaces                     | All          |
| Outgoing Network Interfaces            | All          |
| DNSSEC                                 | ✓            |
| Register DHCP leases                   | ✓            |
| Register DHCP static mappings          | ✓            |
| Register OpenVPN clients               | ✓            |
| DNS Query Forwarding (Forwarding Mode) | ✓ (enabled)  |

---

## 10. Configure Host Overrides (Internal DNS)

Navigate to: `Services > DNS Resolver > Host Overrides`

| Host     | Domain         | IP Address     | Description       |
|----------|----------------|----------------|-------------------|
| bastion  | site2.internal | 192.168.10.10  | Bastion VM        |
| ops      | site2.internal | 192.168.20.1   | Monitoring VM     |
| firewall | site2.internal | 192.168.1.254  | pfSense Firewall  |

---

## 11. DHCP Server Configuration

### DHCP Scopes

| VLAN | Interface | Network | Gateway | DHCP Range |
|------|-----------|---------|---------|------------|
| VLAN 10 (DMZ) | vtnet1.10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.100 – 192.168.10.200 |
| VLAN 20 (Monitoring) | vtnet1.20 | 192.168.20.0/24 | 192.168.20.254 | 192.168.20.100 – 192.168.20.200 |

### Notes

- No lease time customization applied (pfSense default: 7200s)
- Kea DHCP backend used in place of the deprecated ISC DHCP
- All hosts use static IPs configured via Netplan — DHCP pool reserved for future use

---

## 12. Security Best Practices

- WebConfigurator is **only accessible via Admin VPN** — never directly from WAN
- All SSH access to the infrastructure passes through the bastion host (`192.168.10.10`)
- Direct SSH from VPN admin clients to internal VMs is blocked at the firewall level
- Least privilege is enforced between all VLANs — no `any → any` rules
- Emergency kill switch rule on WAN is ready to activate in case of incident

---

## 13. Validation

### Connectivity tests

**From the Bastion VM (VLAN 10):**
```bash
ping -c 2 firewall.site2.internal  # pfSense — DNS resolution test
ping -c 2 google.com               # Internet access test
ssh s1-app                         # SSH to Site 1 App Server via tunnel
ssh s1-db                          # SSH to Site 1 DB Server via tunnel
ssh s2-mt                          # SSH to Monitoring VM
```

**From admin PC (connected to Admin VPN):**
```bash
# Direct SSH to internal VMs — must be blocked
ssh -o ProxyJump=none administrator@192.168.20.1  # should be blocked
ssh -o ProxyJump=none administrator@10.0.10.1     # should timeout

# SSH via bastion — must work
ssh bastion-lucas   # connect to bastion
ssh s1-app          # from bastion
ssh s2-mt           # from bastion
```

---

## ✅ Validation Checklist

- [ ] WAN only accepts UDP 1194 (Admin VPN) and UDP 1195 from S1-FW (`5.196.50.51`)
- [ ] pfSense WebUI accessible via Admin VPN (`https://192.168.100.1`)
- [ ] pfSense S1 WebUI accessible via Admin VPN (`https://10.0.1.254`)
- [ ] Bastion can reach pfSense (`192.168.10.1`) via ICMP and DNS
- [ ] Bastion can SSH into Monitoring VM (`192.168.20.1`)
- [ ] Bastion can SSH into Site 1 VMs via tunnel (`ssh s1-app`, `ssh s1-db`)
- [ ] Monitoring cannot initiate connections to DMZ
- [ ] Internet access (HTTP/HTTPS only) works from both VLANs
- [ ] DNS resolution works internally (`firewall.site2.internal`, `bastion.site2.internal`, `ops.site2.internal`)
- [ ] Site-to-site VPN tunnel `Connected (Success)` in Status → OpenVPN
- [ ] Kill switch rule present on WAN (disabled by default)
- [ ] Direct SSH from VPN Admin to Monitoring VM blocked ✅
- [ ] SSH from Admin VPN to bastion allowed ✅
- [ ] Ansible/Terraform on Monitoring VM can reach Site 1 via SSH over tunnel

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense — Proxmox bridges are not VLAN-aware
- The site-to-site VPN tunnel runs on **UDP 1195**, Admin VPN clients connect on **UDP 1194**
- The bastion requires a static route `10.0.0.0/8 via 192.168.10.1` at the OS level to reach Site 1
- Admin access to pfSense S1 from the Admin VPN requires Hybrid Outbound NAT on S2
- If a VM interface shows `NO-CARRIER` after config changes, a full reboot via Proxmox resolves it
