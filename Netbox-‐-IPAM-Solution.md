## 1. Context and Objectives

In a hybrid infrastructure composed of multiple Proxmox sites (on-prem and remote), managing IP addresses, networks, and devices manually quickly becomes error-prone and difficult to maintain.

An IPAM (IP Address Management) solution is required to:
- Act as a **single source of truth** for network information
- Track IP addresses, subnets, and VLANs
- Document infrastructure components consistently
- Support automation and future scalability

For this project, **NetBox** has been selected as the IPAM solution.

## 2. Selected Solution: NetBox

### Overview

Netbox is an open-source IPAM and DCIM (Data Center Infrastructure Management) tool originally developed by DigitalOcean.

It is widely used in modern infrastructures to document and manage:
- IP addresses and prefixes
- Networks and VLANs
- Devices, virtual machines, and sites

NetBox is API-first and well suited for automated and reproducible infrastructures.

## 3. Why NetBox?

NetBox was chosen because it:
- Is **self-hosted** and suitable for on-prem and hybrid infrastructures
- Is actively maintained and widely adopted
- Provides both **IPAM and infrastructure documentation**
- Exposes a powerful REST API
- Fits well with Infrastructure as Code and automation workflows

It aligns with the project constraints and long-term scalability goals.

## 4. NetBox Installation

### Deployment Model

NetBox will be deployed as a **centralized service** running on a **dedicated service VM**.

- Location: **Remote / Cloud Proxmox Site (Site 2)**
- Reasoning:
  - Centralized visibility across all sites
  - Reduced exposure of critical services on the on-prem site
  - Easier integration when adding new sites later

NetBox is **self-hosted** and not consumed as an external SaaS.

### Installation Overview (High-Level)

The NetBox installation typically includes:
- NetBox application
- PostgreSQL database
- Redis (caching and background tasks)

Installation can be performed using:
- Docker / Docker Compose (preferred for simplicity and reproducibility)
- Or a traditional Linux installation

For this project, the focus is on **understanding usage and integration**, not on advanced customization so **we will use a Docker Compose configuration**.

## 5. Core Usage and Configuration

### Core Concepts Used in This Project

NetBox provides many features; however, only a **subset** is required for a minimal and efficient setup.

The following core objects will be used:

- **Sites**
  - Represent physical or logical locations
  - Example: Site 1 (on-prem), Site 2 (remote)

- **Prefixes**
  - Represent network subnets (e.g. `10.0.0.0/24`)
  - Used to document LAN, DMZ, and admin networks

- **IP Addresses**
  - Assigned to VMs, firewalls, and services
  - Prevents address conflicts

- **Devices / Virtual Machines**
  - Represent firewalls, bastion, Vault, NetBox itself, etc.

- **Roles / Tags**
  - Used to identify the purpose of a device or VM (firewall, service, admin)

### API Usage

NetBox exposes a REST API that allows:
- Querying IP addresses and prefixes
- Updating records automatically
- Integrating with automation tools

In later phases, this API can be used to:
- Keep IPAM data up to date automatically
- Validate infrastructure consistency
- Support future IaC workflows

## 6. Minimal Viable Usage Scope (MVP)

To avoid unnecessary complexity, the project defines a **minimal viable usage scope** for NetBox.

### What Is Explicitly In Scope

- Definition of sites (Site 1 / Site 2)
- Documentation of network prefixes
- IP address allocation for:
  - Firewalls
  - Bastion host
  - Service VMs (Vault, NetBox, Elasticsearch)
- Basic documentation of devices and VMs
- Manual or semi-automated updates

### What Is Explicitly Out of Scope (for Phase 1)

- Advanced DCIM features
- Rack management
- Power and cable modeling
- Full automation with Terraform or Ansible (we will work on this nevertheless)
- Custom plugins

These features may be considered in later project phases.

## 7. Integration with the Infrastructure

NetBox integrates with the infrastructure as follows:

- Acts as the **network source of truth**
- Is accessed by administrators through the bastion host
- Provides network data to automation tools via API
- Helps ensure consistency between documentation and actual deployment

NetBox does **not** enforce network configuration; it documents and validates it.

## 8. Security Considerations

- NetBox is not exposed publicly
- Access is restricted to internal networks
- Authentication is limited to administrators
- API tokens are stored securely (e.g. via Vault)
- Regular backups are required to preserve infrastructure documentation

## 9. Conclusion

NetBox provides a robust and scalable IPAM solution for this hybrid infrastructure project.

By limiting its usage to a well-defined minimal scope, the project benefits from:
- Clear and centralized network documentation
- Reduced configuration errors
- A strong foundation for automation and scalability

This approach aligns with the project’s security, operational, and reproducibility objectives.

## References & Useful Links

### Documentation

- [NetBox Official Documentation](https://netbox.readthedocs.io/)

### Installation

- [NetBox Installation Guide](https://netbox.readthedocs.io/en/stable/installation/)
- [NetBox Docker Deployment](https://github.com/netbox-community/netbox-docker)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)

### Configuration

- [NetBox Configuration Parameters](https://netbox.readthedocs.io/en/stable/configuration/)
- [NetBox Permissions and Roles](https://netbox.readthedocs.io/en/stable/administration/permissions/)

