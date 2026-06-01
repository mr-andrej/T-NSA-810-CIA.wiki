 ## Overview
 
User access to the infrastructure is managed entirely via Ansible. There are two levels of user management:
 
1. **Bastion users** — accounts on the bastion host (`S2-JS`). Defined in `playbooks/bastion.yaml`.
2. **VM users** — accounts on internal VMs (`S1-APP`, `S1-DB`, `S2-MT`). Defined in `playbooks/managed_vms.yaml`.
A user must exist on **both** to have end-to-end access. The bastion generates a dedicated SSH keypair per user, and that keypair is what authenticates the user on internal VMs.
 
---
 
## User Schema
 
Each user has the following attributes:
 
### Bastion user (`playbooks/bastion.yaml`)
 
```yaml
bastion_users:
  - name: lucas           # username on the bastion
    pc_public_key: "..."  # user's local PC public key — used to log into the bastion
    sudo: true            # optional — grants NOPASSWD sudo on the bastion (default: false)
```
 
### VM user (`playbooks/managed_vms.yaml`)
 
```yaml
vm_users:
  - name: lucas                  # must match the bastion username
    bastion_public_key: "..."    # user's bastion-generated public key
    sudo: true                   # optional — grants NOPASSWD sudo on VMs (default: false)
```
 
---
 
## How to Add a New User
 
### Step 1 — Get the user's PC public key
 
Ask the new user to run on their machine:
 
```bash
cat ~/.ssh/id_ed25519.pub
```
 
### Step 2 — Add the user to `playbooks/bastion.yaml`
 
```yaml
bastion_users:
  - name: lucas
    pc_public_key: "ssh-ed25519 AAAA... lucas@pc"
    sudo: true
  - name: paul              # new user
    pc_public_key: "ssh-ed25519 AAAA... paul@pc"
    sudo: false             # no sudo — read-only access
```
 
### Step 3 — Run the bastion playbook
 
```bash
ansible-playbook playbooks/bastion.yaml
```
 
This will:
- Create the user account on the bastion
- Deploy their PC public key in `~/.ssh/authorized_keys`
- Generate a dedicated SSH keypair at `/home/<user>/.ssh/id_ed25519`
- Deploy their SSH client config with shortnames (`ssh s1-app`, etc.)
- Grant sudo if `sudo: true`
### Step 4 — Retrieve the generated bastion public key
 
```bash
ssh bastion-lucas "cat /home/paul/.ssh/id_ed25519.pub"
```
 
Copy the output — this is the key that will be deployed on internal VMs.
 
### Step 5 — Add the user to `playbooks/managed_vms.yaml`
 
```yaml
vm_users:
  - name: lucas
    bastion_public_key: "ssh-ed25519 AAAA... lucas@bastion"
    sudo: true
  - name: paul              # new user
    bastion_public_key: "ssh-ed25519 AAAA... paul@bastion"   # key from step 4
    sudo: false
```
 
### Step 6 — Run the managed VMs playbook
 
```bash
ansible-playbook playbooks/managed_vms.yaml --ask-become-pass
```
 
This will:
- Create the user account on each VM
- Deploy their bastion public key in `~/.ssh/authorized_keys`
- Grant sudo if `sudo: true`
---
 
## Access Matrix
 
| User | Bastion | S1-APP | S1-DB | S2-MT | Sudo (bastion) | Sudo (VMs) |
|------|---------|--------|-------|-------|----------------|------------|
| `lucas` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
 
> **Note:** Granular per-VM access control is not yet implemented. Currently all VM users are deployed on all VMs. Restricting a user to specific VMs (e.g. `paul` → `s1-app` only) is planned for a future ticket once Ansible Vault (#62) is configured.
 
---
 
## Sudo Access
 
Sudo is controlled per user via the `sudo` field. When set to `true`, a sudoers file is created at `/etc/sudoers.d/<username>` with `NOPASSWD:ALL`.
 
| `sudo: true` | `sudo: false` (default) |
|-------------|------------------------|
| Full sudo without password | No sudo access at all |
| Can install packages, restart services, read root files | Can only SSH and use their own files |
 
---
 
## Connection Flow
 
Once a user is set up, the full connection path is:
 
```
User PC
  → (PC private key) → bastion (192.168.10.10)
      → (bastion private key) → S1-APP / S1-DB / S2-MT
```
 
**From the bastion**, the user can use shortnames:
 
```bash
ssh s1-app
ssh s1-db
ssh s2-mt
```
 
**From their local machine** (VPN connected), they can use ProxyJump:
 
```bash
ssh s1-app   # goes through bastion automatically if ~/.ssh/config is set up
```
 
See the [Bastion wiki](wiki-bastion.md) for the full `~/.ssh/config` setup.
 
---
 
## Removing a User
 
To remove a user, delete their entry from both playbooks and add a removal task. For now, removal is done manually on each host:
 
```bash
# On the bastion
sudo userdel -r <username>
sudo rm -f /etc/sudoers.d/<username>
 
# On each VM
sudo userdel -r <username>
sudo rm -f /etc/sudoers.d/<username>
```
 
> Automated user removal via Ansible is planned for a future improvement.
 
---
 
## Current Limitations
 
| Limitation | Status | Notes |
|------------|--------|-------|
| Per-VM access control | ⏳ Planned | All users currently deployed on all VMs. Granular ACL requires Vault (#62) |
| Automated key retrieval | ⏳ Planned | Step 4 (retrieving bastion key) is currently manual |
| User removal playbook | ⏳ Planned | Removal is currently manual |
| SSH keys stored in plaintext | ⏳ Planned | Will be moved to Ansible Vault once #62 is complete |