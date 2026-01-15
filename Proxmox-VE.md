## Context

The project infrastructure is deployed across two sites:
- Site 1: on-premise data center
- Site 2: remote / cloud environment

Virtualization is required to host network and system components while respecting project constraints, security requirements, and operational simplicity.

The chosen virtualization platform for both sites is Promoxmox VE.

## Platform Role in the Architecture

Proxmox VE is used as the virtualization layer on each site.

Its role is to:
- host virtual machines required by the architecture
- provide isolation between infrastructure components
- allow controlled and reproducible deployments
- remain transparent to network and security responsibilities

Proxmox VE does not replace network security components and does not perform firewall or VPN functions by itself.

## Platform Constraints

### Maximum Number of Virtual Machines per Site

Each site is constrained to a maximum of **three virtual machines**.

This constraint enforces:
- clear separation of responsibilities
- minimal infrastructure complexity
- careful role assignment per virtual machine

As a result, each virtual machine must have a well-defined and limited purpose.

## Typical VM Allocation per Site

### Site 2 – Remote / Cloud Environment

The remote site focuses on access control and security entry points.

Typical virtual machines include:
- perimeter firewall and VPN gateway
- bastion host
- optional monitoring or control services

No business applications or databases are hosted on this site.

### Site 1 – On-Premise Data Center

The on-premise site hosts the client workloads.

Typical virtual machines include:
- application servers
- databases
- internal services required by the application

The on-premise environment (Site 1) is not directly exposed to the WAN.

## Linux Installation Requirements

All virtual machines deployed on Proxmox VE are based on Linux operating systems.

General requirements include:
- minimal installation profiles
- removal of unnecessary packages and services
- regular security updates
- system hardening aligned with the VM role

Operating system selection and hardening details are considered implementation topics and are not covered at this stage.

## Network Integration

Proxmox VE integrates with the network architecture by:
- attaching virtual machines to defined network segments
- supporting isolated management and service networks
- enabling clear separation between WAN-facing and internal components

Network routing, firewalling, and VPN tunneling are handled by dedicated components deployed within virtual machines, not by the hypervisor itself.

## Operational Considerations

Operational simplicity is a key design goal.

The platform is used to:
- centralize VM lifecycle management
- simplify backup and recovery strategies
- allow controlled resource allocation
- ensure consistent behavior across sites

## Security Considerations

From a security perspective:
- Proxmox VE is treated as an infrastructure component
- administrative access is restricted and isolated
- virtual machines are hardened individually
- no application-level services are exposed on the hypervisor

Security responsibilities remain clearly separated between the hypervisor, network components, and hosted systems.

## Installation
- [Installation documentation](https://www.proxmox.com/en/products/proxmox-virtual-environment/get-started)

## Configuration
- [Configuration documentation](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)

## Summary

Proxmox VE provides a stable and efficient virtualization foundation for the hybrid infrastructure.

By respecting platform constraints, limiting the number of virtual machines per site, and keeping roles clearly separated, the platform supports a secure, maintainable, and auditable architecture aligned with the project requirements.

## Useful Links and References

- https://www.proxmox.com/en/proxmox-ve
- https://pve.proxmox.com/wiki/Main_Page
- https://en.wikipedia.org/wiki/Proxmox_Virtual_Environment
