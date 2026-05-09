# Runbook — Site 1 Firewall Configuration (pfSense)

## Objective

Configure a **pfSense firewall** on **Site 1 (internal)** to:

- Segment the network using **VLANs (logical segmentation)**
- Provide **internal DNS resolution**
- Restrict traffic to only required services following **least privilege**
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

### Important notes

- Do **not** assign an IP directly on `enp6s18` — leave it without an address, just up
- pfSense must be in `DNS=` **first** in both Netplan and `resolved.conf` for internal DNS to work
- After applying, verify with `ip a` that the sub-interface is UP and has the correct IP
- Verify routing with `ip route` — default gateway must point to pfSense

---

## 5. Firewall Rules

> ⚠️ All interfaces follow a **least privilege** model: only explicitly required traffic is allowed. A `Block all` rule is placed at the end of every interface to deny anything not matched above.
>
> pfSense is a **stateful firewall** — rules only need to allow the initiating direction of a connection. Return traffic is automatically permitted via the state table.

### Firewall Aliases

Navigate to: `Firewall > Aliases > Ports`

| Name        | Type  | Ports    | Description              |
|-------------|-------|----------|--------------------------|
| HTTPS_HTTP  | Port  | 80, 443  | HTTP and HTTPS ports     |

---

### WAN Rules

Navigate to: `Firewall > Rules > WAN`

> The WAN interface has **no direct exposure**. The only allowed inbound traffic is the OpenVPN site-to-site tunnel. All other traffic is blocked.

| # | Action | Protocol | Source        | Destination  | Port | Description                                      |
|---|--------|----------|---------------|--------------|------|--------------------------------------------------|
| 1 | Block  | any      | *             | *            | *    | [EMERGENCY] Kill switch — Block all WAN (disabled by default) |
| 2 | Pass   | UDP      | 5.196.45.7    | WAN address  | 1195 | VPN — Tunnel OpenVPN site-to-site depuis S2-FW   |
| 3 | Block  | any      | *             | *            | *    | Block — Refus de tout trafic WAN non autorisé    |

> **Emergency kill switch:** Rule #1 is disabled by default. In case of incident, enable it to immediately cut all WAN traffic while keeping recovery possible via the console.

---

### LAN Rules

Navigate to: `Firewall > Rules > LAN`

> The LAN interface (`10.0.1.0/24`) only contains pfSense itself — no VMs are connected here. Rules are therefore minimal.

| # | Action | Protocol | Source        | Destination       | Port | Description                                  |
|---|--------|----------|---------------|-------------------|------|----------------------------------------------|
| 1 | Pass   | TCP      | 10.0.1.0/24   | This Firewall     | 443  | Admin — Accès webUI pfSense depuis LAN       |
| 2 | Pass   | TCP/UDP  | 10.0.1.0/24   | This Firewall     | 53   | DNS — Résolution DNS depuis LAN via pfSense  |
| 3 | Block  | any      | *             | *                 | *    | Block — Refus de tout trafic LAN non autorisé |

---

### OPT1 Rules (VLAN 10 — SERVERS)

Navigate to: `Firewall > Rules > OPT1`

> This interface hosts the App Server (`10.0.10.1`). It can query the database, send logs to the monitoring stack on Site 2, and receive updates from the internet. It cannot initiate connections to anything else.

| # | Action | Protocol | Source          | Destination       | Port        | Description                                          |
|---|--------|----------|-----------------|-------------------|-------------|------------------------------------------------------|
| 1 | Pass   | TCP/UDP  | 10.0.10.0/24    | This Firewall     | 53          | DNS — Résolution DNS App Server via pfSense          |
| 2 | Pass   | ICMP     | 10.0.10.0/24    | This Firewall     | *           | ICMP — Ping gateway pour diagnostic                  |
| 3 | Pass   | TCP      | 10.0.10.0/24    | 10.0.20.0/24      | 5432        | DB — App Server vers Database PostgreSQL             |
| 4 | Pass   | TCP      | 10.0.10.0/24    | 192.168.20.0/24   | *           | Monitoring — Envoi logs App Server vers Elasticsearch S2 |
| 5 | Pass   | TCP      | 10.0.10.0/24    | any               | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système App Server         |
| 6 | Block  | any      | *               | *                 | *           | Block — Refus de tout trafic OPT1 non autorisé       |

> **Note:** Rule #4 destination port will be refined once the Elasticsearch/Logstash listening port is confirmed on S2-MT (likely `5044` for Beats or `9200` for the API).

---

### OPT2 Rules (VLAN 20 — DATABASE)

Navigate to: `Firewall > Rules > OPT2`

> This interface hosts the Database Server (`10.0.20.1`). It is the most restricted VLAN — it only accepts inbound connections from the App Server and cannot initiate outbound connections except for DNS and system updates.

| # | Action | Protocol | Source          | Destination       | Port        | Description                                      |
|---|--------|----------|-----------------|-------------------|-------------|--------------------------------------------------|
| 1 | Pass   | TCP      | 10.0.10.0/24    | 10.0.20.0/24      | 5432        | DB — App Server vers Database PostgreSQL         |
| 2 | Pass   | TCP/UDP  | 10.0.20.0/24    | This Firewall     | 53          | DNS — Résolution DNS Database via pfSense        |
| 3 | Pass   | ICMP     | 10.0.20.0/24    | This Firewall     | *           | ICMP — Ping gateway pour diagnostic              |
| 4 | Pass   | TCP      | 10.0.20.0/24    | any               | HTTPS_HTTP  | HTTP/HTTPS — Mises à jour système Database       |
| 5 | Block  | any      | *               | *                 | *           | Block — Refus de tout trafic OPT2 non autorisé   |

---

### OpenVPN Rules

Navigate to: `Firewall > Rules > OpenVPN`

> These rules apply to all traffic arriving through the OpenVPN tunnel interfaces. They restrict what Site 2, VPN admin clients, and the bastion can access on Site 1.
>
> **Bastion access policy:** SSH to internal VMs is only allowed from the bastion host (`192.168.10.10`). Direct SSH from VPN admin clients is explicitly blocked.
>
> **Rule ordering is critical:** Block rules for direct SSH (#3, #4) must appear **before** the inter-sites allow rule (#6).

| # | Action | Protocol | Source              | Destination       | Port | Description                                                          |
|---|--------|----------|---------------------|-------------------|------|----------------------------------------------------------------------|
| 1 | Pass   | TCP      | 172.16.0.0/30       | This Firewall     | 443  | Admin — Accès interface pfSense S1 depuis tunnel VPN                 |
| 2 | Pass   | TCP      | 192.168.100.0/24    | This Firewall     | 443  | Admin — Accès webUI pfSense S1 depuis Admin VPN client               |
| 3 | Block  | TCP      | 192.168.100.0/24    | 10.0.10.0/24      | 22   | Block — SSH direct depuis Admin VPN vers S1-APP (passer par bastion) |
| 4 | Block  | TCP      | 192.168.100.0/24    | 10.0.20.0/24      | 22   | Block — SSH direct depuis Admin VPN vers S1-DB (passer par bastion)  |
| 5 | Pass   | TCP      | 192.168.10.10/32    | 10.0.0.0/8        | 22   | SSH — Bastion S2-JS vers VMs Site 1                                  |
| 6 | Pass   | TCP/UDP  | 192.168.0.0/16      | 10.0.0.0/8        | *    | Inter-sites — Trafic S2 vers réseau S1 via tunnel                    |
| 7 | Block  | any      | *                   | *                 | *    | Block — Refus de tout trafic tunnel non autorisé                     |

> **Bastion SSH access (rule #5):** The bastion routes SSH traffic via `10.0.0.0/8` through the VPN tunnel. This requires a static route on the bastion: `10.0.0.0/8 via 192.168.10.1`.

---

## 6. OpenVPN Client Configuration (Site-to-Site)

Navigate to: `VPN > OpenVPN > Clients`

Edit the S2S client and ensure the following field is set:

| Field                  | Value                                                                 |
|------------------------|-----------------------------------------------------------------------|
| IPv4 Remote Networks   | `192.168.1.0/24, 192.168.10.0/24, 192.168.20.0/24, 192.168.100.0/24` |

> This tells S1-FW which networks are reachable via the tunnel. Without `192.168.10.0/24`, S1 cannot route return traffic to the bastion after an SSH connection.

---

## 7. DHCP Server Configuration

### DHCP Scopes

| VLAN | Interface | Network | Gateway | DNS Server | DHCP Range |
|------|-----------|---------|---------|------------|------------|
| VLAN 10 (SERVERS) | OPT1 | 10.0.10.0/24 | 10.0.10.254 | 10.0.10.254 | 10.0.10.100 – 10.0.10.200 |
| VLAN 20 (DATABASE) | OPT2 | 10.0.20.0/24 | 10.0.20.254 | 10.0.20.254 | 10.0.20.100 – 10.0.20.200 |

> IPs below `.100` are reserved for static host assignments.  
> S1-APP `10.0.10.1`, S1-DB `10.0.20.1`, pfSense OPT1 `10.0.10.254`, pfSense OPT2 `10.0.20.254`

### Configuration Steps

1. Navigate to **Services → DHCP Server**
2. Select OPT1, check **Enable DHCP server on this interface**
3. Set range: `10.0.10.100` → `10.0.10.200`
4. Set DNS Server: `10.0.10.254`
5. Set Gateway: `10.0.10.254`
6. Set Domain Name: `site1.internal`
7. Save, then repeat for OPT2 with corresponding values

### Notes

- No lease time customization applied (pfSense default: 7200s)
- Kea DHCP backend used in place of the deprecated ISC DHCP
- All hosts use static IPs configured via Netplan — DHCP pool reserved for future use

---

## 8. DNS Resolver Configuration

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

### Host Overrides

Navigate to: `Services > DNS Resolver > Host Overrides`

| Host | Domain | IP Address | Description |
|------|--------|------------|-------------|
| app | site1.internal | 10.0.10.1 | App Server |
| db | site1.internal | 10.0.20.1 | Database Server |
| firewall | site1.internal | 10.0.10.254 | pfSense S1-FW |

### Domain Overrides

Navigate to: `Services > DNS Resolver > Domain Overrides`

| Domain | IP | Description |
|--------|----|-------------|
| site2.internal | 172.16.0.1 | Forward Site 2 queries to S2-FW via VPN tunnel |

---

## 9. Validation

### Connectivity tests

**From S1-APP:**
```bash
ping -c 2 app.site1.internal       # Self — DNS resolution test
ping -c 2 db.site1.internal        # DB Server — inter-VLAN DNS test
ping -c 2 firewall.site1.internal  # pfSense — DNS resolution test
ping -c 2 google.com               # Internet access test
```

**From S1-DB:**
```bash
ping -c 2 db.site1.internal        # Self — DNS resolution test
ping -c 2 firewall.site1.internal  # pfSense — DNS resolution test
# ping app.site1.internal should FAIL — DB cannot initiate connections to App
```

**From admin PC (connected to Admin VPN):**
```bash
# Direct SSH — must be blocked
ssh -o ProxyJump=none administrator@10.0.10.1  # should timeout
ssh -o ProxyJump=none administrator@10.0.20.1  # should timeout

# Via bastion — must work
ssh bastion-lucas   # connect to bastion
ssh s1-app          # from bastion
ssh s1-db           # from bastion
```

---

## ✅ Validation Checklist

- [ ] WAN only accepts UDP 1195 from S2-FW (`5.196.45.7`)
- [ ] pfSense WebUI accessible via VPN tunnel (`https://10.0.1.254`)
- [ ] S1-APP can reach pfSense (`10.0.10.254`) via ICMP and DNS
- [ ] S1-DB can reach pfSense (`10.0.20.254`) via ICMP and DNS
- [ ] S1-APP can reach S1-DB on port 5432
- [ ] S1-DB cannot initiate connections to S1-APP
- [ ] Internet access (HTTP/HTTPS only) works from both VLANs
- [ ] DNS resolution works internally (`firewall.site1.internal`, `app.site1.internal`, `db.site1.internal`)
- [ ] DNS forwarding to `site2.internal` operational via VPN
- [ ] DHCP server active on OPT1 and OPT2
- [ ] VPN tunnel established with Site 2 (`Connected (Success)` in Status → OpenVPN)
- [ ] Kill switch rule present on WAN (disabled by default)
- [ ] Direct SSH from VPN Admin to S1-APP blocked ✅
- [ ] Direct SSH from VPN Admin to S1-DB blocked ✅
- [ ] SSH from bastion (`192.168.10.10`) to S1-APP allowed ✅
- [ ] SSH from bastion (`192.168.10.10`) to S1-DB allowed ✅

---

## 📌 Notes

- pfSense uses `vtnetX` interfaces in Proxmox
- VLAN segmentation is logically enforced via pfSense — Proxmox bridges are not VLAN-aware
- Forwarding Mode is disabled on S1-FW to ensure Domain Override for `site2.internal` works correctly
- The site-to-site VPN tunnel runs on **UDP 1195** (not the default 1194)
- All SSH administrative access to Site 1 VMs must pass through the bastion host (`192.168.10.10`)
- The bastion requires a static route `10.0.0.0/8 via 192.168.10.1` to reach Site 1 through the tunnel
- If a VM interface shows `NO-CARRIER` after config changes, a full reboot via Proxmox resolves it
