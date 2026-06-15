## Overview
 
NetBox is the **authoritative source of truth** for the network infrastructure. It runs on the S2-MT monitoring VM and tracks sites, VLANs, prefixes, IP addresses, and devices across both sites.
 
The setup follows a deliberate **hybrid model**:
 
- **Declarative data** (sites, VLANs, prefixes, pfSense/tunnel/WAN IPs) is populated via an Ansible playbook — these are infrastructure components Ansible cannot connect to directly (pfSense firewalls, public WAN IPs, tunnel endpoints).
- **Discovered data** (the 4 managed Linux VMs) is auto-synced from the real infrastructure — Ansible connects to each VM, reads its actual IPs, and pushes them to NetBox.
NetBox then serves as a **dynamic inventory source** for Ansible, closing the loop: the IPAM drives automation rather than living as static documentation.
 
---
 
## Architecture
 
| Component | Value |
|-----------|-------|
| Host | S2-MT (`192.168.20.1`, VLAN 20 Monitoring) |
| NetBox version | 4.2 |
| Database | PostgreSQL (local) |
| Cache / queue | Redis (local) |
| WSGI server | Gunicorn (`127.0.0.1:8001`) |
| Reverse proxy | Nginx (port 80) |
| URL | `http://192.168.20.1` (Admin VPN only) |
| Access | Restricted to Admin VPN (`192.168.100.0/24`) |
 
> Port 8080 on S2-MT is occupied by a separate logging app ("junkyard"). NetBox is served on port 80 via Nginx.
 
---
 
## 1. Deployment (Ansible role)
 
NetBox is deployed via a custom Ansible role (`roles/netbox`) for full transparency and defensibility.
 
### Run
 
```bash
ansible-playbook playbooks/netbox.yaml --ask-become-pass
```
 
### What the role does
 
1. Installs dependencies (PostgreSQL, Redis, Python venv build deps, Nginx)
2. Creates the PostgreSQL database and user
3. Creates the `netbox` system user
4. Clones the NetBox repository at the pinned version
5. Deploys `configuration.py` (DB, Redis, secret key, allowed hosts)
6. Runs the official `upgrade.sh` (venv + migrations + static files)
7. Creates the superuser
8. Deploys Gunicorn + two systemd services (`netbox`, `netbox-rq`)
9. Deploys the Nginx reverse proxy config
### Services
 
```bash
systemctl status netbox       # Gunicorn / web
systemctl status netbox-rq    # background task worker
systemctl status nginx        # reverse proxy
```
 
---
 
## 2. Access Control
 
NetBox must not be reachable from the WAN. Access is limited to Admin VPN clients.
 
### Firewall rule (S2-FW → OpenVPN interface)
 
| Source | Destination | Port | Description |
|--------|-------------|------|-------------|
| `192.168.100.0/24` | `192.168.20.0/24` | `80` | HTTP — NetBox access from Admin VPN |
 
### Validation
 
```bash
# From Admin VPN (connected) — works
curl -I http://192.168.20.1            # HTTP 200
 
# From WAN — blocked (no rule, dropped by default deny)
```
 
---
 
## 3. Populate declarative data
 
The structural and non-managed data is populated via `playbooks/netbox_populate.yaml`.
 
### Run
 
```bash
ansible-playbook playbooks/netbox_populate.yaml
```
 
### What it creates
 
| Category | Items |
|----------|-------|
| Sites | Site 1 - Internal, Site 2 - Cloud |
| VLANs | Servers (10), Database (20) @ Site 1 · DMZ (10), Monitoring (20) @ Site 2 |
| Prefixes | All subnets (LAN, VLANs, Admin VPN, tunnel) |
| Device roles | Firewall, Server |
| Manufacturer / type | Generic / Virtual Machine |
| Devices | S1-FW, S1-APP, S1-DB, S2-FW, S2-JS, S2-MT |
| pfSense / WAN / tunnel IPs | Gateways, public WAN IPs, tunnel endpoints |
 
This playbook is **idempotent** — safe to re-run.
 
> Note: this playbook deliberately does **not** create interfaces/IPs for the 4 managed Linux VMs. Those are handled by the sync playbook (section 4) so they reflect the real infrastructure.
 
---
 
## 4. Sync real infrastructure → NetBox
 
The 4 managed Linux VMs (S1-APP, S1-DB, S2-JS, S2-MT) have their real IPs discovered and pushed to NetBox by `playbooks/netbox_sync.yaml`.
 
### Run
 
```bash
ansible-playbook playbooks/netbox_sync.yaml
```
 
### How it works
 
1. Ansible connects to each VM (via the bastion ProxyJump) and gathers facts
2. It extracts the primary interface and its real IP from `ansible_facts['default_ipv4']`
3. For each VM it ensures, on NetBox (`delegate_to: localhost`):
   - the interface exists (e.g. `enp6s18.10`)
   - the IP address is assigned to that interface
   - the IP is set as the device's primary IPv4
4. Synced IPs are tagged with the description **"Auto-synced from real infrastructure"**
### Why only the 4 VMs?
 
Ansible can only discover IPs on hosts it can SSH into and run Python on. pfSense firewalls (BSD), public WAN IPs, and tunnel endpoints are not Ansible-managed, so they remain declarative (section 3). This mirrors how real-world IPAMs operate — a mix of automated discovery and declared records.
 
### Validating the sync captures real changes
 
```bash
# 1. Add a temporary IP on a VM
ssh s1-app
sudo ip addr add 10.0.10.99/24 dev enp6s18.10
 
# 2. Re-run the sync
ansible-playbook playbooks/netbox_sync.yaml
 
# 3. The new IP appears in NetBox → proves real discovery, not static declaration
```
 
---
 
## 5. NetBox as a dynamic Ansible inventory
 
NetBox feeds the Ansible inventory directly, so the IPAM becomes the operational source of truth.
 
### Inventory file: `inventory/netbox_inventory.yaml`
 
```yaml
plugin: netbox.netbox.nb_inventory
api_endpoint: http://192.168.20.1
token: <NETBOX_TOKEN>
validate_certs: false
 
group_by:
  - sites
  - device_roles
 
compose:
  ansible_host: primary_ip4.address | default('') | ansible.utils.ipaddr('address')
```
 
### Usage
 
```bash
# Show the inventory pulled live from NetBox
ansible-inventory -i inventory/netbox_inventory.yaml --graph
```
 
Output groups devices by site and role:
 
```
@all:
  |--@sites_site1:
  |  |--S1-APP
  |  |--S1-DB
  |  |--S1-FW
  |--@sites_site2:
  |  |--S2-FW
  |  |--S2-JS
  |  |--S2-MT
  |--@device_roles_server: ...
  |--@device_roles_firewall: ...
```
 
If a device is added in NetBox, it appears automatically in the Ansible inventory — no edit to a static `hosts.yaml` needed.
 
---
 
## Required collections & libraries
 
On the Ansible control node:
 
```bash
ansible-galaxy collection install netbox.netbox ansible.utils
pip3 install pynetbox netaddr --break-system-packages
```
 
---
 
## Common gotchas
 
| Symptom | Cause | Fix |
|---------|-------|-----|
| `Duplicate IP address found in global table` | IP already exists on a different (fictive) interface | Keep declarative and discovered data separate; remove fictive `eth0` interfaces, let sync own VM IPs |
| `assigned_object.interface` unsupported | Wrong key name in `netbox_ip_address` | Use `name:` (not `interface:`) inside `assigned_object` |
| `object of type 'dict' has no attribute 'enp6s18_10'` | Jinja can't access fact keys containing a dot | Run the sync per-VM and read `ansible_facts['default_ipv4']` instead of building keys |
| `ansible_host` is a dict, SSH fails | `primary_ip4` returns the full object | Use `primary_ip4.address \| ansible.utils.ipaddr('address')` |
| Prefix becomes `/32` | Converting the netmask incorrectly | Use `ansible_facts['default_ipv4']['prefix']` directly (already `24`) |
| IP column empty in Devices table | Primary IP not set on the device | Add the "set primary IP" task in the sync playbook |
| Superuser login fails after deploy | `createsuperuser` masked by `|| true` | Recreate manually: `sudo -u netbox venv/bin/python netbox/manage.py createsuperuser` |
 
---
 
## Operational notes / future work
 
- **Scheduled sync**: running `netbox_sync.yaml` on a cron (control node or S2-MT) would satisfy "IPAM updated automatically" continuously. Currently run on-demand.
- **Secrets**: the NetBox API token and DB password are in plaintext in the playbooks — to be migrated to Ansible Vault (#62).
- **Default credentials**: change the NetBox admin password (`admin123`) and DB password (`changeme-netbox-2026`) before any non-lab use.
- **Disk**: S2-MT is on a small 7.6 GB root volume — keep an eye on usage (`df -h /`).
 