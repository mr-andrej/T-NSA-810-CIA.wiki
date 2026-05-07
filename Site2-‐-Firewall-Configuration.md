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

Since `vmbr137` operates as a trunk, all frames arriving on the VM's
`enp6s18` interface are VLAN-tagged. Without a sub-interface, Linux
ignores these tagged frames entirely. Creating `enp6s18.10` or
`enp6s18.20` tells the kernel to handle only frames with the matching
VLAN tag.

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

### Important notes

- Do **not** assign an IP directly on `enp6s18` — leave it without an address, just up
- The pfSense OPT2 interface (VLAN 20) uses `192.168.20.254`, the Monitoring VM uses `192.168.20.1`
- pfSense must be in `DNS=` **first** in both Netplan and `resolved.conf` for internal DNS to work
- After applying, verify with `ip a` that the sub-interface is UP and has the correct IP
- Verify routing with `ip route` — default gateway must point to pfSense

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

> The WAN interface exposes only the OpenVPN endpoints. No services are directly accessible from the internet. Administrative access to pfSense is only possible via VPN.

| # | Action | Protocol | Source        | Destination  | Port | Description                                                  |
|---|--------|----------|---------------|--------------|------|--------------------------------------------------------------|
| 1 | Block  | any      | *             | *            | *    | [EMERGENCY] Kill switch — Block all WAN (disabled by default)|
| 2 | Pass   | UDP      | 5.196.50.51   | WAN address  | 1195 | VPN — Tunnel site-to-site depuis S1-FW                      |
| 3 | Pass   | UDP      | any           | WAN address  | 1194 | VPN — Accès Admin VPN clients (certificat requis)            |
| 4 | Block  | any      | *             | *            | *    | Block — Refus de tout trafic WAN non autorisé                |

> **Emergency kill switch:** Rule #1 is disabled by default. In case of incident, enable it to immediately cut all WAN traffic. The bastion host in DMZ remains reachable for recovery via the Admin VPN if needed.
>
> **Temporary admin rules:** During initial setup, HTTP (port 80) and HTTPS (port 443) rules may be present above the block rule to retain WebUI access. These must be removed once admin access via VPN is confirmed working.
>
> **Bogon networks:** pfSense automatically blocks reserved/unassigned IP ranges via the system-level `Block bogon networks` rule — this is enabled by default and does not need to be manually added.

---

### LAN Rules

Navigate to: `Firewall > Rules > LAN`

> The LAN interface (`192.168.1.0/24`) only contains pfSense itself. The `Anti-Lockout Rule` is automatically created by pfSense to prevent admin lockout — do not remove it.

| # | Action | Protocol | Source           | Destination   | Port | Description                                    |
|---|--------|----------|------------------|---------------|------|------------------------------------------------|
| 1 | Pass   | any      | *                | LAN address   | 443, 80 | Anti-Lockout Rule (system, cannot be removed) |
| 2 | Pass   | TCP/UDP  | 192.168.1.0/24   | This Firewall | 53   | DNS — Résolution DNS depuis LAN S2 via pfSense |
| 3 | Block  | any      | *                | *             | *    | Block — Refus de tout trafic LAN non autorisé  |

---

### OPT1 Rules (VLAN 10 — DMZ)

Navigate to: `Firewall > Rules > OPT1`

> This interface hosts the Bastion/Jump Server (`192.168.10.10`). It is the only entry point for external SSH access to the infrastructure. SSH sessions are fully logged and forwarded to Elasticsearch. The bastion can SSH into the Monitoring VLAN and access the internet for system updates only.

| # | Action | Protocol | Source            | Destination       | Port        | Description                                            |
|---|--------|----------|-------------------|-------------------|-------------|--------------------------------------------------------|
| 1 | Pass   | TCP/UDP  | 192.168.10.0/24   | any               | 53          | DNS — Résolution DNS bastion via pfSense et externe    |
| 2 | Pass   | TCP      | 192.168.10.0/24   | 192.168.20.0/24   | 22          | SSH — Rebond bastion vers Monitoring S2                |
| 3 | Pass   | TCP      | 192.168.10.0/24   | any               | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système bastion              |
| 4 | Block  | any      | *                 | *                 | *           | Block — Refus de tout trafic DMZ non autorisé          |

> **SSH logging:** SSH access on the bastion is fully logged and forwarded to Elasticsearch on S2-MT. This is enforced at the OS level on the bastion host, not at the firewall level.

---

### OPT2 Rules (VLAN 20 — Monitoring)

Navigate to: `Firewall > Rules > OPT2`

> This interface hosts the Monitoring/Ops stack (`192.168.20.1`): Ansible, Terraform, Vault, Elasticsearch, Prometheus, Grafana, NetBox. It receives logs from both sites, exposes dashboards to admins via VPN, and pushes configuration to Site 1 via the tunnel.

| # | Action | Protocol | Source            | Destination    | Port        | Description                                              |
|---|--------|----------|-------------------|----------------|-------------|----------------------------------------------------------|
| 1 | Pass   | TCP/UDP  | 192.168.20.0/24   | any            | 53          | DNS — Résolution DNS Monitoring via pfSense et externe   |
| 2 | Pass   | ICMP     | 192.168.20.0/24   | This Firewall  | *           | ICMP — Ping gateway pour diagnostic                      |
| 3 | Pass   | TCP      | 192.168.20.0/24   | 10.0.0.0/8     | 22          | SSH — Ansible/Terraform vers Site 1 via tunnel           |
| 4 | Pass   | TCP      | 192.168.20.0/24   | any            | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système et outils Monitoring   |
| 5 | Block  | any      | *                 | *              | *           | Block — Refus de tout trafic Monitoring non autorisé     |

> **Note:** Grafana, Elasticsearch and NetBox dashboards are accessible to admins via the Admin VPN client (`192.168.100.0/24`) — access is controlled at the OpenVPN rules level, not here.

---

### OpenVPN Rules

Navigate to: `Firewall > Rules > OpenVPN`

> These rules apply to all traffic arriving through both OpenVPN instances (Admin VPN on 1194 and site-to-site tunnel on 1195). They control what VPN clients and Site 1 can access on Site 2.

| # | Action | Protocol | Source              | Destination       | Port | Description                                              |
|---|--------|----------|---------------------|-------------------|------|----------------------------------------------------------|
| 1 | Pass   | TCP      | 192.168.100.0/24    | This Firewall     | 443  | Admin — Accès webUI pfSense S2 depuis Admin VPN client   |
| 2 | Pass   | TCP      | 172.16.0.0/30       | This Firewall     | 443  | Admin — Accès webUI pfSense S2 depuis tunnel VPN         |
| 3 | Pass   | TCP/UDP  | 10.0.0.0/8          | 192.168.0.0/16    | *    | Inter-sites — Trafic S1 vers réseau S2 via tunnel        |
| 4 | Pass   | TCP      | 192.168.100.0/24    | 10.0.0.0/8        | 443  | Admin — Accès webUI pfSense S1 depuis Admin VPN client   |
| 5 | Block  | any      | *                   | *                 | *    | Block — Refus de tout trafic tunnel non autorisé         |

> **Admin VPN client access to S1:** Rule #4 allows the administrator to reach pfSense S1 WebUI (`https://10.0.1.254`) while connected to the Admin VPN. This requires:
> - The OpenVPN server (1194) to have `10.0.0.0/8` in its **IPv4 Local Networks** field so the route is pushed to the client
> - The OpenVPN server (1195, S2S) to have `192.168.100.0/24` in its **IPv4 Local Networks** field so S1 learns the return route
> - **Hybrid Outbound NAT** enabled with a rule: source `192.168.100.0/24` → destination `10.0.0.0/8` → NAT address `172.16.0.2`

---

## 8. OpenVPN Server Configuration

### Admin VPN Server (UDP 1194)

Navigate to: `VPN > OpenVPN > Servers` — edit the `UDP4/1194` instance.

| Field                | Value                                                                  |
|----------------------|------------------------------------------------------------------------|
| Mode                 | Remote Access (SSL/TLS + User Auth)                                    |
| IPv4 Tunnel Network  | `192.168.100.0/24`                                                     |
| IPv4 Local Networks  | `192.168.1.0/24, 192.168.10.0/24, 192.168.20.0/24, 10.0.0.0/8`       |

> The `IPv4 Local Networks` field pushes routes to connecting clients, telling them which networks are reachable via this VPN. `10.0.0.0/8` is included so the admin client can reach Site 1 through the S2S tunnel.

### Site-to-Site VPN Server (UDP 1195)

Navigate to: `VPN > OpenVPN > Servers` — edit the `UDP4/1195` instance.

| Field                | Value                                                                  |
|----------------------|------------------------------------------------------------------------|
| Mode                 | Peer to Peer (SSL/TLS)                                                 |
| IPv4 Tunnel Network  | `172.16.0.0/30`                                                        |
| IPv4 Local Networks  | `192.168.1.0/24, 192.168.10.0/24, 192.168.20.0/24, 192.168.100.0/24` |

> `192.168.100.0/24` must be included here so S1-FW learns the return route for Admin VPN client traffic.

---

## 9. Configure DNS Resolver

Navigate to: `Services > DNS Resolver`

### General Settings

| Option                              | Value        |
|-------------------------------------|--------------|
| Enable DNS Resolver                 | ✓            |
| Network Interfaces                  | All          |
| Outgoing Network Interfaces         | All          |
| DNSSEC                              | ✓            |
| Register DHCP leases                | ✓            |
| Register DHCP static mappings       | ✓            |
| Register OpenVPN clients            | ✓            |
| DNS Query Forwarding (Forwarding Mode) | ✓ (enabled) |

Upstream DNS servers are configured in **System → General Setup → DNS Servers** (e.g. `8.8.8.8`).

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

> IPs below `.100` are reserved for static host assignments.  
> Bastion `192.168.10.10`, Monitoring VM `192.168.20.1`, pfSense OPT2 `192.168.20.254`

### Configuration Steps

1. Navigate to **Services → DHCP Server**
2. Select the target VLAN interface (OPT1 or OPT2)
3. Check **Enable DHCP server on this interface**
4. Set the range: `192.168.x.100` → `192.168.x.200`
5. Set **DNS Server** to the pfSense interface IP (gateway)
6. Save and repeat for each VLAN

### Notes

- No lease time customization applied (pfSense default: 7200s)
- Kea DHCP backend used in place of the deprecated ISC DHCP
- All hosts use static IPs configured via Netplan — DHCP pool reserved for future use

---

## 12. Security Best Practices

- WebConfigurator is **only accessible via Admin VPN** — never directly from WAN
- All SSH access to the infrastructure passes through the bastion host
- SSH sessions on the bastion are fully logged and forwarded to Elasticsearch
- Least privilege is enforced between all VLANs — no `any → any` rules
- Emergency kill switch rule on WAN is ready to activate in case of incident

---

## 13. Validation

### Connectivity tests

**From the Bastion VM (VLAN 10):**
```bash
ping -c 2 firewall.site2.internal  # pfSense — DNS resolution test
ping -c 2 bastion.site2.internal   # self — loopback DNS test
ping -c 2 google.com               # Internet access test
# ping ops.site2.internal should FAIL (ICMP) — firewall blocks DMZ → Monitoring except SSH
```

**From the Monitoring VM (VLAN 20):**
```bash
ping -c 2 firewall.site2.internal  # pfSense — DNS resolution test
ping -c 2 ops.site2.internal       # self — loopback DNS test
ping -c 2 google.com               # Internet access test
# ping bastion.site2.internal should FAIL — Monitoring cannot initiate connections to DMZ
```

**From admin PC (connected to Admin VPN):**
```bash
# Access pfSense S2 WebUI
curl -k https://192.168.100.1

# Access pfSense S1 WebUI via tunnel
curl -k https://10.0.1.254
```

> 0% packet loss on inter-VLAN pings is not expected — firewall rules enforce zone separation. DNS resolution succeeding (name resolves to correct IP) is the validation criterion.

---

## ✅ Validation Checklist

- [ ] WAN only accepts UDP 1194 (Admin VPN) and UDP 1195 from S1-FW (`5.196.50.51`)
- [ ] pfSense WebUI accessible via Admin VPN (`https://192.168.100.1`)
- [ ] pfSense S1 WebUI accessible via Admin VPN (`https://10.0.1.254`)
- [ ] Bastion can reach pfSense (`192.168.10.1`) via ICMP and DNS
- [ ] Bastion can SSH into Monitoring VM (`192.168.20.1`)
- [ ] Monitoring cannot initiate connections to DMZ
- [ ] Internet access (HTTP/HTTPS only) works from both VLANs
- [ ] DNS resolution works internally (`firewall.site2.internal`, `bastion.site2.internal`, `ops.site2.internal`)
- [ ] Site-to-site VPN tunnel `Connected (Success)` in Status → OpenVPN
- [ ] Kill switch rule present on WAN (disabled by default)
- [ ] Ansible/Terraform on Monitoring VM can reach Site 1 via SSH over tunnel

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense — Proxmox bridges are not VLAN-aware
- The site-to-site VPN tunnel runs on **UDP 1195**, Admin VPN clients connect on **UDP 1194**
- Admin access to pfSense S1 from the Admin VPN requires Hybrid Outbound NAT on S2 — see OpenVPN section
- If a VM interface shows `NO-CARRIER` after config changes, a full reboot via Proxmox resolves it
