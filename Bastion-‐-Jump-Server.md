# Bastion Host — S2-JS

## Bastion Location: Remote / Cloud Environment

The bastion host is deployed in a **dedicated VM** on the remote / cloud site and runs a minimal Linux-based operating system.

This choice is driven by two main reasons:
- It follows the architecture described in the subject
- It is the most logical and common design in enterprise environments

Placing the bastion in the cloud environment allows:
- a single, controlled entry point from the WAN
- no direct administrative access to the on-premise data center
- a clear separation between exposure (cloud) and production workloads (on-prem)

The on-premise data center remains fully isolated and is only reachable through private network links.

---

## Bastion Role and Purpose

The bastion host acts as a secure jump point for administrators.

Its responsibilities are limited to:
- providing a controlled SSH access point
- enforcing authentication and access control
- acting as an intermediary between administrators and internal systems

The bastion does not host business logic, applications, or data.

---

## How to Connect to the Bastion

### Prerequisites

You need two things before you can connect:

1. **A VPN certificate** — request one from the infrastructure team. It is used to authenticate against the Admin VPN server on Site 2.
2. **A user account on the bastion** — request one from the infrastructure team. Your SSH public key must be registered on the bastion.

### Step 1 — Connect to the Admin VPN

Import your VPN certificate into your OpenVPN client and connect to:

| Field    | Value           |
|----------|-----------------|
| Server   | `5.196.45.7`    |
| Port     | `1194 / UDP`    |
| Protocol | SSL/TLS + User Auth |

Once connected, you will receive an IP address in the `192.168.100.0/24` range (e.g. `192.168.100.2`).

### Step 2 — Add the bastion to your SSH config

Add the following entry to your `~/.ssh/config` file on your local machine:

```
Host bastion
    HostName 192.168.10.10
    User <your-username>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Replace `<your-username>` with your bastion account name.

### Step 3 — Connect to the bastion

```bash
ssh bastion
```

The bastion is only reachable from the VPN network (`192.168.100.0/24`). Direct connections from the internet are not possible.

---

## Available Jump Targets

Once connected to the bastion, you can SSH to internal VMs using their shortnames. These are pre-configured in `~/.ssh/config` on the bastion for each user.

| Shortname | Hostname / IP     | Site   | Description         |
|-----------|-------------------|--------|---------------------|
| `s1-app`  | `10.0.10.1`       | Site 1 | App Server          |
| `s1-db`   | `10.0.20.1`       | Site 1 | Database Server     |
| `s2-mt`   | `192.168.20.1`    | Site 2 | Monitoring / Ops VM |

From the bastion, simply run:

```bash
ssh s1-app
ssh s1-db
ssh s2-mt
```

> **Note:** Access to each target depends on your user permissions. Not all users have access to all VMs. Contact the infrastructure team if you need access to a specific target.

### One-step connection from your local machine

You can also connect directly to an internal VM in a single command from your local machine, without manually SSHing into the bastion first. Add these entries to your local `~/.ssh/config`:

```
Host s1-app
    HostName 10.0.10.1
    User <your-username>
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host s1-db
    HostName 10.0.20.1
    User <your-username>
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host s2-mt
    HostName 192.168.20.1
    User <your-username>
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Then from your local machine (VPN connected):

```bash
ssh s1-app   # connects to App Server via bastion automatically
ssh s1-db    # connects to Database Server via bastion automatically
ssh s2-mt    # connects to Monitoring VM via bastion automatically
```

---

## Requesting Access

To get access to the bastion, open a request with the infrastructure team providing:

1. Your **SSH public key** (`cat ~/.ssh/id_ed25519.pub`)
2. The **VMs you need access to** (`s1-app`, `s1-db`, `s2-mt`)

The team will:
- Create your user account on the bastion
- Register your SSH public key
- Deploy your bastion key to the requested target VMs
- Provide you with a VPN certificate if you don't have one

---

## Bastion Environment Philosophy

The bastion host follows a strict minimalism principle. It is designed to expose the smallest possible attack surface while still fulfilling its role.

### What Is Required on the Bastion

Only essential components are installed and enabled:
- SSH server (hardened configuration)
- User account management
- Basic system logging
- Network tools required for administration
- Security updates and minimal system services

### What Is Not Required on the Bastion

The following elements must not be present on the bastion:
- Application services
- Databases
- Development tools
- Web servers
- Unused network services

The bastion is not a workstation and not a general-purpose server.

---

## SSH Hardening

The bastion SSH daemon is configured with the following security settings:

| Setting                | Value  | Reason                                              |
|------------------------|--------|-----------------------------------------------------|
| `PermitRootLogin`      | `no`   | Root login is never allowed                         |
| `PasswordAuthentication` | `no` | Only SSH key authentication is accepted             |
| `PubkeyAuthentication` | `yes`  | Required — each user must have a registered key     |
| `AllowUsers`           | explicit list | Only declared users can connect               |
| `MaxAuthTries`         | `3`    | Limits brute-force attempts                         |
| `X11Forwarding`        | `no`   | No graphical forwarding                             |
| `AllowTcpForwarding`   | `yes`  | Required for ProxyJump to work                      |
| `LogLevel`             | `VERBOSE` | All connections are fully logged                 |

This configuration is managed by Ansible and stored in the GitOps repository. Manual changes to `/etc/ssh/sshd_config` will be overwritten on the next playbook run.

---

## Network Access Summary

| From                        | To                      | Port | Allowed |
|-----------------------------|-------------------------|------|---------|
| Admin VPN (`192.168.100.x`) | Bastion (`192.168.10.10`) | 22  | ✅ Yes  |
| Internet (WAN)              | Bastion                 | any  | ❌ No   |
| Bastion                     | S1-APP (`10.0.10.1`)    | 22   | ✅ Yes  |
| Bastion                     | S1-DB (`10.0.20.1`)     | 22   | ✅ Yes  |
| Bastion                     | S2-MT (`192.168.20.1`)  | 22   | ✅ Yes  |
| Admin VPN                   | S1-APP / S1-DB / S2-MT  | 22   | ❌ No — must go through bastion |

---

## Security Considerations

Key security principles applied to the bastion:
- No direct access to internal systems from the WAN
- Centralized and auditable administrative entry point
- SSH key authentication only — no passwords
- Per-user accounts with granular access to target VMs
- Minimal installed surface
- All connections logged via `LogLevel VERBOSE`

---

## Bastion Scope and Architecture Clarification

The bastion is a single virtual machine with a clearly defined role. It is not the entirety of the remote / cloud site.

The remote / cloud environment contains other VMs:
- S2-FW — firewall and VPN endpoint
- S2-MT — monitoring, ops, and IPAM stack

The bastion itself remains a dedicated VM whose sole purpose is administrative access. Administrators connect to the bastion, then reach internal systems through private networks or VPN tunnels.
