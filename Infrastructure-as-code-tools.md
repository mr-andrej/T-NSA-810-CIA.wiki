# Context

Hybrid infrastructure with two Proxmox sites (on-premise and remote), hosting a core set of services including VPN, firewall, IPAM, and observability tools. The infrastructure needs to be scalable for future site additions and fully reproducible using automation.

# Infrastructure as Code (IaC) Overview

This project uses a hybrid IaC strategy:
Terraform for provisioning infrastructure resources (VMs, networks, IPAM objects).
Ansible for configuration management and service setup (VPN, firewalls, bastion, observability stack).
This combination allows a clear separation of responsibilities, with Terraform handling declarative infrastructure creation and Ansible enforcing configuration and security policies.

## Provisioning: Terraform

Terraform is used to define and provision the infrastructure resources required for the project.
This includes:
* Virtual machines on Proxmox
* Networks and subnets
* IPAM objects in NetBox
* Basic templates and bridges

### Why are we using Terraform?

1. Declarative, versionable infrastructure
1. Idempotent and reproducible provisioning
1. Provider ecosystem (Proxmox, NetBox)
1. Supports multi-site, scalable architecture
1. Enables GitOps workflows and CI/CD integration

## Configuration: Ansible

Ansible is used to configure and manage software, security, and services on provisioned resources, including:
* pfSense firewalls and rules
* OpenVPN site-to-site connections
* Bastion host setup
* Elasticsearch observability stack
* DNS forwarding
* VM hardening (optional host-level firewall)

### Why are we using Ansible?

1. Agentless and easy to integrate
1. Strong support for service configuration and secrets
1. Idempotent operations for configuration consistency
1. Excellent for orchestration of multi-step setups
1. Well-suited for emergency procedures and kill-switch operations

# IaC Technology Choice

## Selected Solution

Terraform for infrastructure provisioning

Ansible for configuration management

## Alternatives Considered

**Pulumi**

IaC in general-purpose languages (Python, TypeScript)

Powerful but less mature for Proxmox

Higher complexity for a small-scale project

**SaltStack / Chef / Puppet**

Configuration management only

Overkill for 3 VMs per site

Complex agent architecture, less suitable for ephemeral VMs

**Cloud-init only**

Useful for initial bootstrapping

Not sufficient for full service configuration or multi-site orchestration

# Final Decision

A hybrid approach using Terraform + Ansible is adopted to clearly separate provisioning and configuration responsibilities, ensuring scalability, reproducibility, and maintainability.

# Installation

Terraform: provisioning of Proxmox VMs and networks, NetBox objects. https://developer.hashicorp.com/terraform/install

Ansible: configuration of OS, firewalls, VPN, bastion host, and observability services. https://docs.ansible.com/#get_started

# Configuration

Terraform configuration: modules for Proxmox VMs, network, and NetBox

Ansible configuration: playbooks and roles for VPN, firewalls, Bastion, Elasticsearch, and DNS 

# References & Links

Terraform Proxmox Provider: https://registry.terraform.io/providers/Telmate/proxmox/latest/docs

Terraform NetBox Provider: https://registry.terraform.io/providers/netbox-community/netbox/latest/docs

Ansible Documentation: https://docs.ansible.com/

GitOps / CI/CD Best Practices: https://www.gitops.tech/