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

  ## 0. Prerequisites (operator laptop, one-time)

  | Requirement | How |
  |---|---|
  | Ansible collections | `cd ansible && ansible-galaxy collection install -r requirements.yml` |
  | `hvac` (Vault lib, on the controller) | Prefer a venv: `python3 -m venv ~/.venvs/ansible && ~/.venvs/ansible/bin/pip install ansible hvac`. Quick alternative (user-scoped): `python3 -m
  pip install --user --break-system-packages hvac`. **Don't** `apt install python3-hvac` — too old for `community.hashi_vault`. |
  | Vault CA cert | `~/.ansible/vault-ca.crt` ← s2_mt `/etc/ssl/certs/vault-ca.crt` |
  | Vault AppRole secret_id | `~/.ansible/vault-secret-id` (`chmod 600`) — mint per the DB runbook step 1B |
  | Admin VPN | OpenVPN session up (`tun0`) |

  Check Vault: `curl --cacert ~/.ansible/vault-ca.crt https://192.168.20.1:8200/v1/sys/health` → `sealed:false`.

  ## 1. Authorize your laptop key on the app VM (one-time)

  ```bash
  cat ~/.ssh/id_ed25519_NSA.pub | ssh bastion 'ssh <you>@10.0.10.1 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"'
  ```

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
  | `No module named 'hvac'` | install hvac for the controller's Python (see prereqs) |
  | `sudo: a password is required` on localhost | vault pre-tasks need `become: false` (already set in `app.yaml`) |
  | `Vault is unavailable …` | `~/.ansible/vault-secret-id` missing (DB runbook step 1B) |
  | `/healthz` fails / DB error | secret mismatch — `app.yaml` and `db.yaml` must read the same `secret/infra/postgresql/app` |
  | `http://10.0.10.1/` hangs from VPN | missing Admin-VPN→site1 firewall rule (step 3) |
  | `app.site1.internal` → NXDOMAIN | s2_fw: Forwarding Mode OFF, Save+Apply, **restart unbound** |
  | resolves via `@192.168.100.1` but not by default | `resolvectl domain tun0 '~site1.internal'` (step 4) |