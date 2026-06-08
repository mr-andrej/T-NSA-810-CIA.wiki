# Infrastructure as Code (IaC) Overview

This project uses a hybrid IaC strategy:
- **Terraform** for provisioning infrastructure resources (VMs, networks, IPAM objects)
- **Ansible** for configuration management and service setup (VPN, firewalls, bastion, monitoring)

This combination allows a clear separation of responsibilities, with Terraform handling declarative infrastructure creation and Ansible enforcing configuration and security policies.

---

## Provisioning: Terraform

Terraform is used to define and provision the infrastructure resources required for the project.

This includes:
- Virtual machines on Proxmox
- Networks and subnets
- IPAM objects in NetBox
- Basic templates and bridges

### Why are we using Terraform?

1. Declarative, versionable infrastructure
2. Idempotent and reproducible provisioning
3. Provider ecosystem (Proxmox, NetBox)
4. Supports multi-site, scalable architecture
5. Enables GitOps workflows and CI/CD integration

---

## Configuration: Ansible

Ansible is used to configure and manage software, security, and services on provisioned resources, including:

- pfSense firewalls and rules
- OpenVPN site-to-site connections
- Bastion host setup and SSH hardening
- JUNKyard deployment and configuration on S2-MT
- rsyslog forwarding configuration on all Linux VMs
- DNS forwarding
- VM hardening (optional host-level firewall)

### Why are we using Ansible?

1. Agentless and easy to integrate
2. Strong support for service configuration and secrets
3. Idempotent operations for configuration consistency
4. Excellent for orchestration of multi-step setups
5. Well-suited for emergency procedures and kill-switch operations

### A Note on JUNKyard and Ansible

JUNKyard is a custom-built Go binary developed as part of this project. It is not available as a standard package and cannot be installed via `apt` or a package manager. The Ansible role for JUNKyard therefore handles:

1. Copying the pre-built binary to `/usr/local/bin/junkyard-server` on S2-MT
2. Creating the `junkyard` system user and `/var/lib/junkyard` directory
3. Deploying the systemd service unit from `systemd/junkyard.service`
4. Running `systemctl daemon-reload && systemctl enable --now junkyard.service`

The binary must be compiled before running the playbook:

```bash
cd junkyard/
go build -o bin/junkyard-server ./cmd/junkyard-server
```

Then the playbook picks it up from `bin/junkyard-server` and deploys it. This is a deliberate trade-off: full automation is preserved, but the build step is manual since cross-compiling a Go binary is simpler and more reliable than installing a Go toolchain on S2-MT via Ansible.

For rsyslog forwarding on Linux VMs (S1-APP, S1-DB, S2-JS), Ansible deploys a single config file:

```yaml
- name: Deploy JUNKyard rsyslog forwarding rule
  copy:
    dest: /etc/rsyslog.d/99-junkyard.conf
    content: "*.* @@192.168.20.1:5514\n"
  notify: Restart rsyslog
```

pfSense VMs (S1-FW, S2-FW) require manual configuration via the pfSense web UI — Ansible does not manage pfSense remote syslog settings.

---

## IaC Technology Choice

### Selected Solution

- Terraform for infrastructure provisioning
- Ansible for configuration management

### Alternatives Considered

**Pulumi**
- IaC in general-purpose languages (Python, TypeScript)
- Powerful but less mature for Proxmox
- Higher complexity for a small-scale project

**SaltStack / Chef / Puppet**
- Configuration management only
- Overkill for 3 VMs per site
- Complex agent architecture, less suitable for ephemeral VMs

**Cloud-init only**
- Useful for initial bootstrapping
- Not sufficient for full service configuration or multi-site orchestration

---

## Final Decision

A hybrid approach using Terraform + Ansible is adopted to clearly separate provisioning and configuration responsibilities, ensuring scalability, reproducibility, and maintainability.

JUNKyard deployment is handled by a dedicated Ansible role with a manual pre-build step, which is a pragmatic compromise given it is a custom binary rather than a standard package.

---

## Installation

- **Terraform**: provisioning of Proxmox VMs and networks, NetBox objects — https://developer.hashicorp.com/terraform/install
- **Ansible**: configuration of OS, firewalls, VPN, bastion host, and monitoring services — https://docs.ansible.com/#get_started
- **Go** (for building JUNKyard): https://go.dev/doc/install

---

## Configuration

- **Terraform**: modules for Proxmox VMs, network, and NetBox
- **Ansible**: playbooks and roles for VPN, firewalls, bastion, JUNKyard, and DNS

---

## References & Links

- Terraform Proxmox Provider: https://registry.terraform.io/providers/Telmate/proxmox/latest/docs
- Terraform NetBox Provider: https://registry.terraform.io/providers/netbox-community/netbox/latest/docs
- Ansible Documentation: https://docs.ansible.com/
- JUNKyard Repository: https://github.com/mr-andrej/junkyard
- GitOps / CI/CD Best Practices: https://www.gitops.tech/
