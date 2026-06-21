> **Technical wiki page** — describes the concrete implementation of the
> strategy defined in the [[Vault ‐ Secrets Management]] page. Update on
> every structural change.

## Overview

HashiCorp Vault acts as the **single source of truth** for every secret in
the infrastructure (API tokens, passwords, SSH keys, VPN certs). No secret
is committed to the repo anymore, neither in clear text nor through
`ansible-vault`.

- **Location**: VM **s2_mt** (`192.168.20.1`), Site 2, VLAN 20 Monitoring.
- **Co-located with**: NetBox (IPAM) and JUNKyard (logs).
- **API**: `https://192.168.20.1:8200` (HTTPS, internal self-signed CA).
- **Access**: from the bastion (humans via `userpass`), from operator
  workstations (Ansible via `approle`). No WAN exposure.

## Diagram — authentication flow

```
┌────────────────────────┐       ┌────────────────────┐
│ Admin (laptop)         │       │ Ansible (laptop)   │
│ ~/.ansible/vault-ca.crt│       │ ~/.ansible/        │
│                        │       │   vault-secret-id  │
└───────────┬────────────┘       └─────────┬──────────┘
            │ userpass login                │ AppRole login
            ▼                               ▼
        Admin VPN  ───►  pfSense S2  ───►  bastion s2_js
                                              │
                                              │ tunnel/route
                                              ▼
                                ┌──────────────────────────┐
                                │  s2_mt 192.168.20.1      │
                                │  ┌────────────────────┐  │
                                │  │ vault.service      │  │
                                │  │  :8200 HTTPS       │  │
                                │  │  storage: file     │  │
                                │  │  audit: file       │  │
                                │  └────────────────────┘  │
                                │  + NetBox, JUNKyard      │
                                └──────────────────────────┘
```

## Getting started — onboarding a new developer

This section walks a new developer from "I just received my credentials"
to "I ran my first playbook". Estimated time: ~15 min.

### 0. What you receive out of band

An existing admin sends you (over Signal / 1Password, **never** the repo):

| Item | Used for |
| --- | --- |
| `vault-ca.crt` | Trusting Vault's self-signed TLS cert |
| Your `userpass` username + initial password | Human CLI login (debugging, `vault kv get`) |
| AppRole `role_id` + `secret_id` | Authenticating Ansible playbooks |
| Bastion SSH access | Your SSH public key was already added to Vault by the admin |

You must also be connected to the **Admin VPN** (`192.168.100.0/24`) —
without it, nothing routes to Vault.

### 1. Install prerequisites

```bash
# macOS
brew tap hashicorp/tap && brew install hashicorp/tap/vault ansible

# Debian / Ubuntu
sudo apt install ansible
# Vault CLI: https://developer.hashicorp.com/vault/install

# Ansible collections used by the playbooks
ansible-galaxy collection install -r ansible/requirements.yml
```

### 2. Place the files locally

```bash
mkdir -p ~/.ansible
mv ~/Downloads/vault-ca.crt ~/.ansible/vault-ca.crt
chmod 600 ~/.ansible/vault-ca.crt

printf '%s' '<secret_id you received>' > ~/.ansible/vault-secret-id
chmod 600 ~/.ansible/vault-secret-id
```

Both paths are **gitignored** — never commit them.

### 3. Export environment variables

Add to your `~/.zshrc` / `~/.bashrc`:

```bash
export VAULT_ADDR=https://192.168.20.1:8200
export VAULT_CACERT=$HOME/.ansible/vault-ca.crt
```

Then `source ~/.zshrc`.

### 4. Smoke test — can you reach Vault?

```bash
vault status
```

Expected: `Initialized: true`, `Sealed: false`. If you get a TLS error or
a timeout, jump to [Troubleshooting](#troubleshooting).

### 5. Log in as a human (userpass)

```bash
vault login -method=userpass username=<your-username>
# enter the initial password
```

**Change the initial password immediately**:

```bash
vault write auth/userpass/users/<your-username>/password password=<new-password>
```

You can now browse secrets per the `admin-ops` policy:

```bash
vault kv list secret/
vault kv get secret/netbox/db
```

### 6. Test the AppRole login (what Ansible does under the hood)

```bash
ROLE_ID='<role_id given to you>'
SECRET_ID=$(cat ~/.ansible/vault-secret-id)

vault write auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"
```

You should see a `token` field. The playbooks do exactly this through
[`ansible/tasks/vault_login.yml`](../../ansible/tasks/vault_login.yml) —
if this works, your playbooks will work.

### 7. Run your first playbook

```bash
cd ansible/
ansible-playbook playbooks/bastion.yaml --check    # dry-run first
ansible-playbook playbooks/bastion.yaml            # for real
```

No `--ask-vault-pass` anymore — every secret is pulled from Vault at
runtime.

### 8. You're set

When in doubt, `vault kv list secret/` is the fastest way to discover
what is available. See the [secret inventory](#secret-inventory-kv-v2-paths)
above for the map and the [command cheat-sheet](#command-cheat-sheet) below
for day-to-day commands.

## Architectural choices (and why)

| Decision | Reason |
| --- | --- |
| Vault co-located on s2_mt | 3-VMs-per-site constraint — no dedicated VM available |
| `file` storage backend | Lighter than Raft (~30–50 MB saved); sufficient for a single node |
| Vault UI disabled (`ui = false`) | Saves ~20 MB of RAM; every op goes through the CLI from the bastion |
| `disable_mlock = true` | Swap is enabled on s2_mt, mlock not possible |
| `MemoryMax=200M` (systemd) | Hard ceiling to protect NetBox from a Vault memory leak |
| Shamir 3-of-5 unseal | Robust (tolerates loss of 2 keys); auto-unseal not possible (transit would require a second Vault) |
| AppRole `secret_id` off-repo | No secret in the repo, explicit distribution to each operator |
| `ansible-vault` removed | No secret left in `group_vars/`; a single management mechanism |

## Secret inventory (KV v2 paths)

| Path | Fields | Consumed by |
| --- | --- | --- |
| `secret/infra/proxmox/site1` | `api_user`, `api_token_id`, `api_token_secret` | `playbooks/proxmox_snapshot.yaml` |
| `secret/infra/proxmox/site2` | same | same |
| `secret/infra/ssh/admins/lucas` | `public_key` | `bastion.yaml`, `managed_vms.yaml` |
| `secret/infra/ssh/admins/paul` | `public_key` | same |
| `secret/infra/ssh/admins/andrej` | `public_key` | same |
| `secret/infra/ssh/bastion` | `private_key`, `public_key` | `managed_vms.yaml` (public key only) |
| `secret/netbox/db` | `password` | `netbox.yaml` |
| `secret/netbox/django` | `secret_key` | `netbox.yaml` |
| `secret/netbox/superuser` | `password` | `netbox.yaml` |
| `secret/netbox/api` | `token` | `netbox_populate.yaml`, `netbox_sync.yaml`, `netbox_cleanup.yaml` |
| `secret/vpn/site2-ca` | `cert`, `key` | DR only (pfSense handles it at runtime) |
| `secret/vpn/s2s-site1-client` | `cert`, `key`, `tls_auth` | DR only |
| `secret/firewall/pfsense/site1` | `admin_password` | DR only |
| `secret/firewall/pfsense/site2` | `admin_password` | DR only |

## Auth methods & policies

| Auth | For | Policies |
| --- | --- | --- |
| `approle` (`ansible-deploy`) | Ansible | `ansible-deploy`, `ansible-netbox` |
| `userpass` (1 account per member) | Human admins | `admin-ops` |

HCL policies are versioned in [`policies/`](../../policies/):

- `ansible-deploy.hcl` — read `secret/data/infra/*`
- `ansible-netbox.hcl` — read `secret/data/netbox/*`
- `admin-ops.hcl` — read/write `secret/data/*` + policy/auth management
- `audit-read.hcl` — read audit metadata (read-only, no secrets)

## Firewall rules (s2_fw, pfSense UI)

To add manually (s2_fw is not yet IaC):

**OPT1 (DMZ — bastion)**

| Source | Dest | Port | Description |
| --- | --- | --- | --- |
| `192.168.10.0/24` | `192.168.20.1/32` | `8200/tcp` | Vault from bastion |

**OpenVPN (Admin VPN)**

| Source | Dest | Port | Description |
| --- | --- | --- | --- |
| `192.168.100.0/24` | `192.168.20.1/32` | `8200/tcp` | Vault from Admin VPN |

WAN: no change, Vault is never exposed.

## Operational procedures

### Initial deployment

```bash
ansible-galaxy collection install -r ansible/requirements.yml
ansible-playbook ansible/playbooks/vault.yaml
```

Then manual bootstrap: see
[`docs/secret-management/bootstrap.md`](bootstrap.md).

### Unseal after an s2_mt reboot

Coordinate **3 team members** (each holds 1 Shamir key):

```bash
ssh s2-mt
export VAULT_ADDR=https://192.168.20.1:8200
export VAULT_CACERT=/etc/vault.d/tls/ca.crt

vault status                        # Sealed: true
vault operator unseal <key-1>
vault operator unseal <key-2>
vault operator unseal <key-3>
vault status                        # Sealed: false ✓
```

### Add a new secret

```bash
vault kv put secret/<path> key1=value1 key2=value2
```

Then reference it from a playbook:

```yaml
pre_tasks:
  - import_tasks: tasks/vault_login.yml
  - name: Fetch secret
    set_fact:
      my_secret: "{{ lookup('community.hashi_vault.vault_kv2_get', '<path>', url=vault_addr, ca_cert=vault_ca_cert, token=vault_token).data.data.key1 }}"
```

### Add a new consuming service

1. Define the required read scope.
2. Create a dedicated policy in `policies/<service>.hcl`.
3. Load it: `vault policy write <service> policies/<service>.hcl`.
4. Create a dedicated AppRole:
   ```bash
   vault write auth/approle/role/<service> \
       token_policies=<service> token_ttl=1h
   ```
5. Distribute `role_id` + `secret_id` to the service out of band.

### Add a human admin

```bash
vault write auth/userpass/users/<new> \
    password=<initial> policies=admin-ops
```

The new admin then logs in and changes their password (see
[`access-policy.md`](access-policy.md)).

### Remove an admin

```bash
vault delete auth/userpass/users/<leaver>
```

If that person held a Shamir key → run `vault operator rekey` to regenerate
all keys (see [`disaster-recovery.md`](disaster-recovery.md) scenario 2).

### Secret rotation

See [`rotation.md`](rotation.md) — schedule and procedures per type.

### Command cheat-sheet

Quick reference for the day-to-day commands. "Where" tells you on which
host to run it; "Policy" is the Vault policy required.

| Command | Where | Policy | Purpose |
| --- | --- | --- | --- |
| `vault status` | laptop or s2_mt | none | Health + seal status |
| `vault login -method=userpass username=<you>` | laptop | none | Human login |
| `vault token lookup` | laptop | none | Inspect current token (TTL, policies) |
| `vault token renew` | laptop | none | Extend token lifetime |
| `vault kv list secret/` | laptop | `admin-ops` or read | Browse paths |
| `vault kv get secret/<path>` | laptop | read on path | Read a secret |
| `vault kv put secret/<path> k=v` | laptop | `admin-ops` | Write / update a secret |
| `vault kv delete secret/<path>` | laptop | `admin-ops` | Soft-delete latest version |
| `vault policy list` / `vault policy read <name>` | laptop | `admin-ops` | Inspect policies |
| `vault policy write <name> policies/<name>.hcl` | laptop | `admin-ops` | Push a policy from the repo |
| `vault read sys/health` | laptop | none | Detailed health JSON |
| `vault audit list` | laptop | `admin-ops` | List active audit devices |
| `vault write auth/approle/login role_id=… secret_id=…` | laptop / CI | none | What Ansible does to log in |
| `vault operator unseal <key>` | `ssh s2-mt` | none | Unseal after reboot (×3) |
| `vault operator rekey` | `ssh s2-mt` | root | Regenerate Shamir keys |
| `sudo journalctl -u vault -f` | `ssh s2-mt` | sudo | Follow Vault logs |
| `sudo systemctl restart vault` | `ssh s2-mt` | sudo | Restart (triggers re-seal) |

## Disaster Recovery

See [`disaster-recovery.md`](disaster-recovery.md) for the 4 scenarios:

1. s2_mt reboot (Vault sealed)
2. Loss of a Shamir key
3. Restore from snapshot
4. Full rebuild

Automatic daily snapshots at 03:30 in
`/home/administrator/junkyard/vault-snapshots/`, 14-day retention.

## Troubleshooting

### "x509: certificate signed by unknown authority"

The operator is missing the CA cert. Retrieve `vault-ca.crt` from
`ansible/files/vault-ca.crt` (generated by the Vault role) and place it in
`~/.ansible/vault-ca.crt`.

### "approle: failed to validate SecretID"

The `secret_id` in `~/.ansible/vault-secret-id` is expired or revoked.
Request a new secret_id from an admin:

```bash
vault write -force -field=secret_id auth/approle/role/ansible-deploy/secret-id
```

Paste it into `~/.ansible/vault-secret-id`.

### Vault is sealed after a failing playbook

An undocumented s2_mt reboot probably happened (update, OOM kill). See
DR scenario 1 above.

### Audit log saturated

```bash
ssh s2-mt
sudo logrotate -f /etc/logrotate.d/vault    # force the rotation
df -h /var/log
```

If the disk is full, lower the retention in `/etc/logrotate.d/vault` or
prune old journals manually.

### Vault TLS cert expired

Symptom: every client fails with a TLS error. Regenerate:

```bash
ansible-playbook ansible/playbooks/vault.yaml --tags tls
```

The "Restart Vault" handler fires, Vault restarts → manual re-unseal.

### "MemoryLimit reached" in `journalctl -u vault`

Vault is hitting the 200 MB systemd limit — either load increased (more
clients), or there's a memory leak. Bump it temporarily in
`/etc/systemd/system/vault.service.d/override.conf` then investigate.

## References

- Strategic wiki page: [[Vault ‐ Secrets Management]]
- Detailed architecture: [`docs/secret-management/architecture.md`](architecture.md)
- Bootstrap: [`docs/secret-management/bootstrap.md`](bootstrap.md)
- Access policy: [`docs/secret-management/access-policy.md`](access-policy.md)
- Rotation: [`docs/secret-management/rotation.md`](rotation.md)
- Disaster Recovery: [`docs/secret-management/disaster-recovery.md`](disaster-recovery.md)
- Ansible code: [`ansible/roles/vault/`](../../ansible/roles/vault/)
- HCL policies: [`policies/`](../../policies/)
- HashiCorp Vault docs: <https://developer.hashicorp.com/vault/docs>
