# Architecture Overview

## Proxmox VE – Virtualization Layer

### Role in the Architecture

Proxmox VE is used as the **bare-metal virtualization platform** on both sites of the hybrid infrastructure:

- **Site 1:** On-premises data center  
- **Site 2:** Remote / cloud environment  

Its role is limited to providing a **reliable and consistent virtualization layer**. Proxmox VE is responsible for:

- hosting all virtual machines required by the architecture  
- ensuring isolation between infrastructure components  
- enabling controlled, reproducible, and documented deployments  
- providing a common baseline across all current and future sites  

Proxmox VE does **not** handle routing, firewalling, or VPN termination.  
All network security and access control functions are explicitly delegated to virtual machines deployed on top of the platform, in accordance with the project requirements.

### Platform Constraints

#### Maximum Number of Virtual Machines per Site

Each Proxmox site is limited to a maximum of **three (3) virtual machines**.

This constraint is imposed by the project subject and directly influences the architectural design. It enforces:

- strict separation of responsibilities  
- reduced operational complexity  
- clearer security boundaries  
- easier scalability and documentation  

As a result, each virtual machine is assigned a **single, well-defined role** and does not combine unrelated responsibilities.

### Site-Specific Proxmox Usage

Although both sites rely on the same virtualization technology, their **functional roles differ**, which impacts how virtual machines are allocated.

#### Site 1 – On-Premises (Internal Network)

**Primary focus:** local control and internal workloads.

Site 1 hosts business-critical and internal components. It is never directly exposed to the WAN.

Typical VM allocation on Site 1:
- **Application VM** – internal applications and/or website  
- **Database VM** – internal data storage  
- **Internal Services VM** – supporting services required by the application stack  

Security on Site 1 is enforced using **host-based firewalls (nftables)** on each virtual machine.  
This provides internal segmentation, least-privilege access, and a local emergency cut-off capability without introducing a WAN-facing perimeter firewall.

#### Site 2 – Remote / Cloud (Control and Access Layer)

**Primary focus:** secure external access and control points.

Site 2 acts as the entry point to the infrastructure and hosts security and operational components.

Typical VM allocation on Site 2:
- **Perimeter Firewall / VPN VM** – site-to-site VPN termination, filtering, DNS forwarding  
- **Bastion Host VM** – controlled administrative access via SSH over VPN  
- **Monitoring / Ops VM** – observability, logs, and operational tooling  

No business applications or databases are deployed on Site 2, which minimizes exposure in case of compromise.

### Scalability Considerations

The Proxmox-based design supports the addition of future sites without architectural changes.

For any new site:
- Proxmox VE is deployed as the virtualization layer  
- the same 3-VM limit applies  
- roles follow the same patterns (internal workloads or control components)  

Inter-site connectivity is extended using additional site-to-site VPN links, while keeping centralized access and consistent security rules.

This approach establishes a clear and reusable architectural baseline aligned with the project’s scalability objectives.

---