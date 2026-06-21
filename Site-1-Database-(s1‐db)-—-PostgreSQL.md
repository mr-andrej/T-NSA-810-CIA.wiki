**Goal:** Deploy PostgreSQL on `s1-db` with an application database (`appdb` / `appuser`) whose credential is sourced from **HashiCorp Vault**. Reachable only from the SERVERS VLAN (app)
  and the bastion (admins).

  ## Architecture

  | Item | Value |
  |---|---|
  | Host | `s1_db` — `10.0.20.1`, DATABASE VLAN |
  | Database / role | `appdb` / `appuser` |
  | Tables | `healthcheck` (deploy self-test), `visits` (created by the app) |
  | Secret | Vault `secret/infra/postgresql/app` (`username`, `password`) |
  | Allowed clients | `10.0.10.0/24` (app) + `192.168.10.0/24` (bastion), via `pg_hba` + firewall |
  | Code | `ansible/roles/postgresql/`, `ansible/playbooks/db.yaml` |
  | `hvac` (Vault lib, controller) | venv: `python3 -m venv ~/.venvs/ansible && ~/.venvs/ansible/bin/pip install ansible hvac` — or user-scoped `pip install --user --break-system-packages hvac`. Not `apt install python3-hvac` (too old). |

  > **SSH access model:** bastion = pure ProxyJump relay (no standing fleet keys);
  > per-user accounts + keys distributed from Vault by `managed_vms.yaml` (accountability +
  > central revocation). Future hardening: an SSH CA issuing short-lived per-user
  > certificates (pairs with Vault's SSH secrets engine) to remove `authorized_keys` sprawl.

  ## 0. Prerequisites (operator laptop, one-time)

  | Requirement | How |
  |---|---|
  | Ansible collections | `cd ansible && ansible-galaxy collection install -r requirements.yml` |
  | Vault CA cert | `~/.ansible/vault-ca.crt` ← copy from s2_mt `/etc/ssl/certs/vault-ca.crt` (public) |
  | Vault AppRole secret_id | `~/.ansible/vault-secret-id` (`chmod 600`) — see step 1B if missing |
  | Admin VPN | OpenVPN session up (`tun0`, `192.168.100.x`) |
  | SSH access to the VMs | Provisioned centrally by `managed_vms.yaml`. See "SSH access" below. |

  Check Vault before deploying:

  ```bash
  curl --cacert ~/.ansible/vault-ca.crt https://192.168.20.1:8200/v1/sys/health
  # expect "sealed":false, http 200   (000 → see Troubleshooting)
  ```

  ## 1. Store the database credential in Vault

  ### A. Write the secret (run `vault` on s2_mt)

  ```bash
  ssh -t bastion 'ssh -t <you>@192.168.20.1'
  export VAULT_ADDR=https://192.168.20.1:8200
  export VAULT_CACERT=/etc/ssl/certs/vault-ca.crt
  unset VAULT_TOKEN
  vault login -method=userpass username=<you>
  vault kv put secret/infra/postgresql/app username=appuser password='<app-password>'
  vault kv get secret/infra/postgresql/app
  exit
  ```

  | Vault path | Keys |
  |---|---|
  | `secret/infra/postgresql/app` | `username=appuser`, `password=<app-password>` |

  > Reproducible alternative: `POSTGRESQL_APP_PASSWORD=… scripts/vault-populate.sh`.
  > **Hygiene:** `vault login` echoes the token and `kv put password=…` is in shell history — clear the terminal; for real secrets use `password=-` (stdin). **Never paste Vault tokens/Shamir
  keys into chat/AI.**

  ### B. (If missing) mint an AppRole secret_id

  On s2_mt (needs `admin-ops`): `vault write -f -field=secret_id auth/approle/role/ansible-deploy/secret-id`
  Then on your laptop:

  ```bash
  umask 077; printf '%s' '<secret_id>' > ~/.ansible/vault-secret-id; chmod 600 ~/.ansible/vault-secret-id
  ```

  ## 2. SSH access (provisioned via Ansible — do not hand-edit `authorized_keys`)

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

  ## 3. Deploy

  ```bash
  cd ansible
  ansible-playbook playbooks/db.yaml -e ansible_user=<you>
  ```

  Installs PostgreSQL, binds to the DATABASE VLAN, opens `pg_hba.conf` to the app + bastion networks (`scram-sha-256`), creates `appdb`/`appuser` (password from Vault), enriches local
  logging, and seeds + reads back a `healthcheck` row.

  **Expected:** `failed=0`; final task prints the healthcheck row.

  > Don't use `--check` on the first deploy — `postgresql_db`/`_table` error against a non-existent DB.

  ## 4. Verify

  ```bash
  ssh bastion 'ssh <you>@10.0.20.1 "sudo -u postgres psql -d appdb -c \"\\dt\""'
  ssh bastion 'ssh <you>@10.0.20.1 "sudo -u postgres psql -d appdb -c \"SELECT * FROM healthcheck;\""'
  ```

  - [ ] `db.yaml` ran `failed=0`
  - [ ] `healthcheck` row reads back
  - [ ] `10.0.20.1:5432` reachable from the app server, **not** from the Admin VPN

  ## Troubleshooting

  | Symptom | Fix |
  |---|---|
  | `curl …8200…` → `http=000` | S2-FW missing Admin-VPN→Vault rule (`192.168.100.0/24 → 192.168.20.1:8200`) |
  | `curl …8200…` → curl error 77 | `~/.ansible/vault-ca.crt` missing — copy from s2_mt |
  | `sudo: a password is required` on localhost | vault pre-tasks need `become: false` (already set in `db.yaml`) |
  | `Vault is unavailable …` | `~/.ansible/vault-secret-id` missing — step 1B |
  | `UNREACHABLE … publickey` | Your account/key isn't on the VM yet — add keys to Vault `infra/ssh/admins/<you>` and run `managed_vms.yaml` (don't hand-append). Pass `-e ansible_user=<you>`. |