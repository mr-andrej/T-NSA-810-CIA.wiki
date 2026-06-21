**Goal:** Deploy the `visitapp` Go web app on `s1-app`, backed by the Site 1 PostgreSQL database, reachable **only over the Admin VPN** at `http://app.site1.internal/`.

  > **Depends on:** the database runbook completed — `appdb`/`appuser` exist and the Vault secret `secret/infra/postgresql/app` is populated (the app reads the **same** secret).

  ## Architecture

  | Item | Value |
  |---|---|
  | Host | `s1_app` — `10.0.10.1`, SERVERS VLAN |
  | Service | `visitapp` — Go binary, systemd, user `visitapp`, binds `:80` via `CAP_NET_BIND_SERVICE` |
  | DB | PostgreSQL `10.0.20.1:5432`, `appdb`/`appuser` (password from Vault) |
  | Endpoints | `/` (logs visitor IP + UA → `visits`, shows recent), `/healthz` |
  | Access | Admin VPN `192.168.100.0/24` → s2_fw → tunnel → `:80` |
  | Code | `ansible/roles/webapp/`, `ansible/playbooks/app.yaml` |

  > **SSH access model:** bastion = pure ProxyJump relay (no standing fleet keys);
  > per-user accounts + keys distributed from Vault by `managed_vms.yaml` (accountability +
  > central revocation). Future hardening: an SSH CA issuing short-lived per-user
  > certificates (pairs with Vault's SSH secrets engine) to remove `authorized_keys` sprawl.

  ## 0. Prerequisites (operator laptop, one-time)

  | Requirement | How |
  |---|---|
  | Ansible collections | `cd ansible && ansible-galaxy collection install -r requirements.yml` |
  | `hvac` (Vault lib, controller) | venv: `python3 -m venv ~/.venvs/ansible && ~/.venvs/ansible/bin/pip install ansible hvac` — or user-scoped `pip install --user --break-system-packages hvac`. Not `apt install python3-hvac` (too old). |
  | Vault CA cert | `~/.ansible/vault-ca.crt` ← s2_mt `/etc/ssl/certs/vault-ca.crt` |
  | Vault AppRole secret_id | `~/.ansible/vault-secret-id` (`chmod 600`) — mint per the DB runbook step 1B |
  | Admin VPN | OpenVPN session up (`tun0`) |
  | SSH access to the VMs | Provisioned centrally by `managed_vms.yaml` — **not** by hand. See "SSH access" below. |


  Check Vault: `curl --cacert ~/.ansible/vault-ca.crt https://192.168.20.1:8200/v1/sys/health` → `sealed:false`.

  ## 1. SSH access (provisioned via Ansible)

  VM access is managed centrally: `managed_vms.yaml` creates your personal account on
  each managed VM (`site1_app`, `site1_db`, `site2_mt`) and installs your authorized key
  from Vault `secret/infra/ssh/admins/<you>` (with sudo). Ansible then reaches the VM
  **through the bastion via ProxyJump** (set in the inventory) — the bastion is a pure
  TCP relay and holds no fleet credentials.

  **If you're a new operator (one-time):**

  1. Store your public keys in Vault (on s2_mt, or via `scripts/vault-populate.sh`):
     ```bash
     vault kv put secret/infra/ssh/admins/<you> \
         pc_public_key='ssh-ed25519 AAAA... you@laptop' \
         bastion_public_key='ssh-ed25519 AAAA... you@bastion'
     ```
     - `pc_public_key` → authorized on the **bastion** (first hop, from your laptop)
     - `bastion_public_key` → deployed to the **VMs** by `managed_vms.yaml` (final hop)
  2. Deploy it to the VMs:
     ```bash
     cd ansible
     ansible-playbook playbooks/managed_vms.yaml -e ansible_user=<you>
     ```

  > *Do not* `cat key >> ~/.ssh/authorized_keys` on a VM by hand — it creates untracked
  > drift outside Vault/Ansible and isn't centrally revocable. If you bootstrapped a host
  > that way, fold the key into Vault and re-run `managed_vms.yaml`, then remove the manual entry.

  ## 2. Deploy

  ```bash
  cd ansible
  ansible-playbook playbooks/app.yaml -e ansible_user=<you>
  ```

  Installs `golang-go`, copies the Go sources, builds `visitapp` on the host, deploys the systemd unit (DB URL from Vault), starts it, and asserts `/healthz` → `200`.

  **Expected:** `failed=0`; final task shows `visitapp /healthz returned 200: ok`.

  ## 3. Allow Admin VPN → app (firewall, on S2-FW)

  **S2-FW → Firewall → Rules → OpenVPN → Add** (above the final Block-all):

  | Field | Value |
  |---|---|
  | Action / Protocol | Pass / TCP |
  | Source | Network — `192.168.100.0/24` |
  | Destination | Network — `10.0.10.0/24`  *(SERVERS VLAN only — **not** DB VLAN `10.0.20.0/24`)* |
  | Destination port | `80` to `80` |
  | Description | `App S1 — HTTP depuis Admin VPN` |

  → Save → **Apply Changes**

  > **Least privilege:** keep the destination at `10.0.10.0/24:80`, not `10.0.0.0/8`/any — a blanket rule would expose PostgreSQL at the network layer.

  Test: `timeout 6 bash -c 'cat </dev/null >/dev/tcp/10.0.10.1/80' && echo OPEN || echo BLOCKED`

  ## 4. Friendly DNS name (on S2-FW)

  `s1_fw` already publishes `app.site1.internal → 10.0.10.1`; s2_fw forwards the zone.

  **S2-FW → Services → DNS Resolver → Domain Overrides → Add:**

  | Domain | Lookup Server IP |
  |---|---|
  | `site1.internal` | `172.16.0.2` (s1_fw tunnel IP) |

  → Save → **Apply Changes** → **Status → Services → restart `unbound`**.

  > **"Enable Forwarding Mode" must be OFF** or the override is ignored over the VPN.

  Test: `nslookup app.site1.internal 192.168.100.1` → expect `10.0.10.1`. If it resolves there but not by default, route `.internal` to the tunnel DNS: `sudo resolvectl domain tun0
  '~site1.internal'` (runtime-only; durable fix = push `dhcp-option DOMAIN-ROUTE site1.internal` from the VPN server).

  ## 5. Verify

  ```bash
  curl -s http://10.0.10.1/ | grep -i "IP address"     # from the VPN
  ssh bastion 'ssh <you>@10.0.20.1 "sudo -u postgres psql -d appdb -c \"SELECT id, ip, visited_at FROM visits ORDER BY id DESC LIMIT 5;\""'
  ```

  - [ ] `app.yaml` ran `failed=0`; `/healthz` → `200`
  - [ ] Refreshing `http://10.0.10.1/` increments the count; new rows in `appdb.visits`
  - [ ] `http://app.site1.internal/` opens in the browser over the Admin VPN

  ## Troubleshooting

  | Symptom | Fix |
  |---|---|
  | `sudo: a password is required` on localhost | vault pre-tasks need `become: false` (already set in `app.yaml`) |
  | `Vault is unavailable …` | `~/.ansible/vault-secret-id` missing (DB runbook step 1B) |
  | `/healthz` fails / DB error | secret mismatch — `app.yaml` and `db.yaml` must read the same `secret/infra/postgresql/app` |
  | `http://10.0.10.1/` hangs from VPN | missing Admin-VPN→site1 firewall rule (step 3) |
  | `app.site1.internal` → NXDOMAIN | s2_fw: Forwarding Mode OFF, Save+Apply, **restart unbound** |
  | resolves via `@192.168.100.1` but not by default | `resolvectl domain tun0 '~site1.internal'` (step 4) |