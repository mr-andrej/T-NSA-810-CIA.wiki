## Overview

DNS forwarding between Site 1 and Site 2 is handled by pfSense on both sites. Each pfSense acts as the authoritative DNS resolver for its own internal domain and forwards queries for the other site's domain via the VPN tunnel.

```
Site 2 VM asks: "what is app.site1.internal?"
    → S2-FW resolver (192.168.10.1)
        → Domain Override: site1.internal → 172.16.0.2 (S1-FW via tunnel)
            → S1-FW resolver answers: 10.0.10.1
```

---

## Architecture

| Site | Domain | Resolver IP | Tunnel IP |
|------|--------|-------------|-----------|
| Site 1 | `site1.internal` | `10.0.10.254` / `10.0.20.254` | `172.16.0.2` |
| Site 2 | `site2.internal` | `192.168.10.1` / `192.168.20.254` | `172.16.0.1` |

---

## S1-FW Configuration

### DNS Resolver Settings

Navigate to: `Services → DNS Resolver → General Settings`

| Option | Value |
|--------|-------|
| Enable DNS Resolver | ✓ |
| DNS Query Forwarding | ✗ **(disabled — required for Domain Overrides to work)** |

### Host Overrides

Navigate to: `Services → DNS Resolver → Host Overrides`

| Host | Domain | IP | Description |
|------|--------|----|-------------|
| `app` | `site1.internal` | `10.0.10.1` | App Server |
| `db` | `site1.internal` | `10.0.20.1` | Database Server |
| `firewall` | `site1.internal` | `10.0.10.254` | pfSense S1-FW |

### Domain Overrides

Navigate to: `Services → DNS Resolver → Domain Overrides`

| Domain | Lookup Server | Description |
|--------|--------------|-------------|
| `site2.internal` | `172.16.0.1` | Forward Site 2 queries to S2-FW via tunnel |

### Firewall Rules (OpenVPN interface)

Navigate to: `Firewall → Rules → OpenVPN`

Two rules must allow DNS queries to reach S1-FW:

| Source | Destination | Port | Description |
|--------|-------------|------|-------------|
| `192.168.0.0/16` | `This Firewall` | `53 TCP/UDP` | DNS from Site 2 VMs via tunnel |
| `172.16.0.0/30` | `This Firewall` | `53 TCP/UDP` | DNS from S2-FW resolver via tunnel |

> The second rule is critical — when S2-FW processes a Domain Override, the query originates from `172.16.0.1` (the tunnel IP), not from a VM IP. Without this rule, S2-FW's resolver cannot reach S1-FW's DNS.

---

## S2-FW Configuration

### DNS Resolver Settings

Navigate to: `Services → DNS Resolver → General Settings`

| Option | Value |
|--------|-------|
| Enable DNS Resolver | ✓ |
| DNS Query Forwarding | ✗ **(disabled — required for Domain Overrides to work)** |

### Host Overrides

Navigate to: `Services → DNS Resolver → Host Overrides`

| Host | Domain | IP | Description |
|------|--------|----|-------------|
| `bastion` | `site2.internal` | `192.168.10.10` | Bastion VM |
| `ops` | `site2.internal` | `192.168.20.1` | Monitoring / IPAM VM |
| `firewall` | `site2.internal` | `192.168.1.254` | pfSense S2-FW |

### Domain Overrides

Navigate to: `Services → DNS Resolver → Domain Overrides`

| Domain | Lookup Server | Description |
|--------|--------------|-------------|
| `site1.internal` | `172.16.0.2` | Forward Site 1 queries to S1-FW via tunnel |

---

## Internal Hostnames Reference

### Site 1

| Hostname | IP | Description |
|----------|----|-------------|
| `app.site1.internal` | `10.0.10.1` | App Server (S1-APP) |
| `db.site1.internal` | `10.0.20.1` | Database Server (S1-DB) |
| `firewall.site1.internal` | `10.0.10.254` | pfSense S1-FW |

### Site 2

| Hostname | IP | Description |
|----------|----|-------------|
| `bastion.site2.internal` | `192.168.10.10` | Bastion / Jump Server (S2-JS) |
| `ops.site2.internal` | `192.168.20.1` | Monitoring / IPAM VM (S2-MT) |
| `firewall.site2.internal` | `192.168.1.254` | pfSense S2-FW |

---

## Validation

### From Site 2 (bastion or any VM)

```bash
nslookup app.site1.internal 192.168.10.1      # → 10.0.10.1
nslookup db.site1.internal 192.168.10.1       # → 10.0.20.1
nslookup firewall.site1.internal 192.168.10.1 # → 10.0.10.254
```

### From Site 1 (S1-APP or S1-DB)

```bash
nslookup bastion.site2.internal 10.0.10.254   # → 192.168.10.10
nslookup ops.site2.internal 10.0.10.254       # → 192.168.20.1
nslookup firewall.site2.internal 10.0.10.254  # → 192.168.1.254
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `NXDOMAIN` for `*.site1.internal` from Site 2 | Domain Override missing or wrong on S2-FW | Add `site1.internal → 172.16.0.2` in S2-FW Domain Overrides |
| Query times out even with correct Domain Override | Forwarding Mode enabled on destination pfSense | Disable DNS Query Forwarding on S1-FW |
| S2-FW resolver can't reach S1-FW DNS | Missing firewall rule for `172.16.0.0/30 → This Firewall:53` on S1-FW | Add the rule in S1-FW OpenVPN interface |
| `NXDOMAIN` for `*.site2.internal` from Site 1 | Domain Override missing or wrong on S1-FW | Add `site2.internal → 172.16.0.1` in S1-FW Domain Overrides |

---

## Notes

- **Forwarding Mode must be disabled** on both pfSense instances. When enabled, pfSense forwards all queries to upstream DNS servers (e.g. `8.8.8.8`) and ignores Domain Overrides entirely.
- DNS queries for `*.site1.internal` from Site 2 VMs go through two hops: VM → S2-FW resolver → S1-FW resolver.
- The VPN tunnel (`172.16.0.0/30`) must be up for inter-site DNS to work. If the tunnel drops, internal hostnames from the other site will fail to resolve.
