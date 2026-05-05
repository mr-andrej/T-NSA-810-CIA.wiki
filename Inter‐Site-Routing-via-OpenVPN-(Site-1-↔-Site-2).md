## Objective

Configure routing to allow controlled communication between Site 1 and Site 2 LANs through the existing site-to-site OpenVPN tunnel.

| Site | Subnet |
|------|--------|
| Site 1 — DATABASE (VLAN 20) | `10.0.20.0/24` |
| Site 1 — SERVERS (VLAN 10) | `10.0.10.0/24` |
| Site 2 — DMZ (VLAN 10) | `192.168.10.0/24` |
| Site 2 — Monitoring (VLAN 20) | `192.168.20.0/24` |

---

## Architecture

Traffic between sites flows through the OpenVPN tunnel established between:
- **Site 1 pfSense** (client) → `5.196.50.51`
- **Site 2 pfSense** (server) → `5.196.45.7:1195`
- **Tunnel virtual addresses** → `172.16.0.1` (server) / `172.16.0.2` (client)

---

## 1. OpenVPN Remote Networks Configuration

### Site 1 — Client (`VPN → OpenVPN → Clients`)

| Field | Value |
|-------|-------|
| IPv4 Remote network(s) | `192.168.10.0/24, 192.168.20.0/24` |

### Site 2 — Server (`VPN → OpenVPN → Servers`)

| Field | Value |
|-------|-------|
| IPv4 Local network(s) | `192.168.10.0/24, 192.168.20.0/24` |
| IPv4 Remote network(s) | `10.0.10.0/24, 10.0.20.0/24` |

> After saving, restart the OpenVPN client on Site 1 via **Status → OpenVPN → restart** to force route negotiation.

---

## 2. Routing Table Verification

After restart, verify routes are present on Site 1 via **Diagnostics → Routes** :

| Destination | Gateway | Interface |
|-------------|---------|-----------|
| `192.168.10.0/24` | `172.16.0.1` | ovpnc1 |
| `192.168.20.0/24` | `172.16.0.1` | ovpnc1 |

*Screenshot — Diagnostics → Routes showing VPN routes*

---

## 3. Firewall Rules

### Site 1 — OPT2 (DATABASE — `10.0.20.0/24`)

Navigate to `Firewall → Rules → OPT2` :

| Action | Protocol | Source | Destination | Description |
|--------|----------|--------|-------------|-------------|
| Pass | IPv4 ICMP | OPT2 subnets | This Firewall | Allow ICMP to pfSense |
| Pass | IPv4 * | OPT2 subnets | * | Allow all outbound |

### Site 2 — OpenVPN

Navigate to `Firewall → Rules → OpenVPN` :

| Action | Protocol | Source | Destination | Description |
|--------|----------|--------|-------------|-------------|
| Pass | IPv4 * | * | * | Allow Site1 traffic |

> Site 1 OpenVPN rules must also be configured to allow inbound traffic from Site 2.

---

## 4. Guest VM Configuration (Ubuntu — Netplan)

VMs must use VLAN sub-interfaces to communicate through pfSense. Example for S1-DB (VLAN 20) :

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
      addresses: [10.0.20.1/24]
      nameservers:
        addresses: [10.0.20.254, 8.8.8.8]
        search: [site1.internal]
      routes:
        - to: default
          via: 10.0.20.254
```

Apply with:
```bash
sudo netplan apply
```

> ⚠️ Do not assign an IP directly on `enp6s18` — leave it without an address, just up.  
> The VLAN sub-interface (`enp6s18.20`) handles all tagged traffic.

---

## 5. Verification

### From S1-DB (Site 1 → Site 2)

```bash
ping 10.0.20.254      # pfSense Site 1 OPT2 — local gateway
ping 192.168.20.1     # Monitoring VM Site 2 — cross-site via VPN
```

Expected result: 0% packet loss on both.

---

## 6. Notes

- Routing survives service restart as routes are re-negotiated by OpenVPN on reconnect
- Only intended subnets are routable through the tunnel — no default route is pushed
- Inter-VLAN traffic within each site remains governed by local pfSense firewall rules
- The tunnel virtual network (`172.16.0.0/30`) is not exposed to VMs

# Inter-Site Traffic Verification (Site 1 ↔ Site 2)

## Objective

Verify that authorized inter-site traffic flows correctly through the OpenVPN tunnel and that unauthorized traffic is blocked, in line with least-privilege principles.

---

## Test Scenarios

### Allowed Flows

| Source | Destination | Protocol | Expected Result |
|--------|-------------|----------|-----------------|
| S1-DB (`10.0.20.1`) | S2-MT (`192.168.20.1`) | ICMP | ✅ Pass via VPN |
| S2-JS (`192.168.10.10`) | S2-MT (`192.168.20.1`) | TCP 22 | ✅ Pass (SSH allowed) |
| S1-APP (`10.0.10.10`) | S1-DB (`10.0.20.1`) | TCP 5432 | ✅ Pass (SQL allowed) |

### Blocked Flows

| Source | Destination | Protocol | Expected Result |
|--------|-------------|----------|-----------------|
| S2-MT (`192.168.20.1`) | S2-JS (`192.168.10.10`) | ICMP | ❌ Blocked (inter-VLAN) |
| S1-DB (`10.0.20.1`) | S1-APP (`10.0.10.10`) | ICMP | ❌ Blocked (inter-VLAN) |
| Any | WAN direct | Any | ❌ Blocked (no WAN exposure) |

---

## Test Results

### ✅ S1-DB → S2-MT (via VPN tunnel)

```bash
administrator@s1-db:~$ ping 192.168.20.1
```

*Screenshot — ping 192.168.20.1 from S1-DB showing 0% packet loss*

> Traffic routes through `ovpnc1` tunnel — confirmed by pfSense routing table showing `192.168.20.0/24` via `172.16.0.1`.

---

### ✅ S2-JS → S2-MT (SSH allowed)

```bash
administrator@s2-js:~$ ping 192.168.20.1
```

*Screenshot — ping S2-MT from S2-JS*

---

### ❌ S2-MT → S2-JS (inter-VLAN blocked)

```bash
administrator@s2-mt:~$ ping 192.168.10.10
```

*Screenshot — ping S2-JS from S2-MT showing blocked/unreachable*

> Blocked by pfSense OPT2 rule: `Block OPT2 subnets → OPT1 subnets`.

---

### ❌ S1-DB → S1-APP (inter-VLAN blocked)

```bash
administrator@s1-db:~$ ping 10.0.10.10
```

*Screenshot — ping S1-APP from S1-DB showing blocked/unreachable*

> Blocked by pfSense Site 1 OPT2 rule: deny inter-VLAN traffic.

---

## VPN Encryption Verification

The VPN tunnel uses the following encryption parameters (configured on both pfSense endpoints):

| Parameter | Value |
|-----------|-------|
| Protocol | UDP4 |
| Mode | Peer to Peer (SSL/TLS) |
| Data Ciphers | AES-256-GCM, AES-128-GCM, CHACHA20-POLY1305 |
| Digest | SHA256 |
| Tunnel Network | `172.16.0.0/30` |

Traffic between sites is fully encrypted end-to-end through the tunnel. No plaintext inter-site traffic is exposed on the WAN interface.

*Screenshot — Status → OpenVPN showing tunnel connected with bytes sent/received*

---

## Routing Verification

On pfSense Site 1 (**Diagnostics → Routes**), the following VPN routes are present after tunnel establishment:

| Destination | Gateway | Interface |
|-------------|---------|-----------|
| `192.168.10.0/24` | `172.16.0.1` | ovpnc1 |
| `192.168.20.0/24` | `172.16.0.1` | ovpnc1 |

*Screenshot — Diagnostics → Routes showing VPN routes via ovpnc1*

> Routes are automatically re-negotiated on OpenVPN reconnect — routing survives service restart.

---

## Reproducibility

All tests can be reproduced by:

1. Ensuring the OpenVPN tunnel is connected (**Status → OpenVPN**)
2. Running the ping commands above from the respective VMs
3. Verifying firewall rules are applied (**Firewall → Rules → OPT1/OPT2/OpenVPN**)

---

## Notes

- Default policy on all interfaces is **DENY ALL** — only explicitly allowed traffic passes
- No direct WAN exposure exists for any VM — all administrative access goes through the VPN
- Inter-VLAN traffic within each site is governed by local pfSense firewall rules
- The VPN tunnel network (`172.16.0.0/30`) is not directly accessible from VMs