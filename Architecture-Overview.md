# Proxmox VE – Virtualization Layer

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

# Network Architecture

### Design Principles

The network architecture is designed according to the following principles:
- strict separation of traffic types (admin / services)
- least privilege access between network segments
- no direct WAN exposure of internal workloads
- scalability for future site integration

These principles are explicitly required by the project subject and guide all network design decisions.

### Site 1 – Internal Network (On-Premises)

**Purpose:** host internal services and business workloads.

#### Network Segment
- **Site 1 LAN (Services)**
  - IP range: `10.0.1.0/24`
  - Hosts application servers, databases, and internal services
  - Not exposed to the WAN

All virtual machines on Site 1 use **host-based firewalls (nftables)** to restrict access to strictly required ports and sources.

There is no public DMZ on Site 1.  
Services are intentionally accessible **only through internal routing over the VPN**, ensuring minimal exposure.

### Site 2 – Remote / Cloud Network

**Purpose:** act as the security and access control layer.

#### Network Segment

- Admin Network (VPN)
  - IP range: 192.168.20.0/24
  - Terminates site-to-site VPN and admin VPN connections
  - Hosts the perimeter firewall (pfSense), bastion host, and operational tooling
  - Access to monitoring and ops services is restricted via bastion and firewall rules

No business applications or databases are deployed on Site 2.

### VPN Integration and Routing

A site-to-site VPN connects Site 1 and Site 2.

- VPN termination point: **Site 2 (pfSense)**
- Routed subnets:
  - `10.0.1.0/24` (Site 1 – Services LAN)
  - `192.168.20.0/24` (Site 2 – Admin)

All administrative access to Site 1 transits through:
1. VPN
2. Bastion host
3. Internal routing

### DNS Forwarding

DNS forwarding is implemented between sites to allow internal name resolution.

- Site 2 acts as the primary DNS forwarder
- Internal domains (e.g. `.internal`) are resolved across the VPN
- No internal DNS zones are exposed externally

### IP Addressing and IPAM Compatibility

The IP addressing scheme follows a simple and extensible convention:
- one `/24` subnet per site and per role
- no overlapping address spaces
- prefixes are documented and managed in NetBox (IPAM)

This design ensures compatibility with automation and simplifies onboarding of additional sites.

### Risks and Mitigations

**Risk:** overlapping subnets between sites  
**Mitigation:** centralized IPAM (NetBox) as the source of truth

**Risk:** excessive lateral movement  
**Mitigation:** strict firewall rules and segmented access paths

**Risk:** loss of control in case of incident  
**Mitigation:** emergency cut-off via VPN and firewall rules without impacting recovery

### Scalability

The network architecture is designed to support additional sites.

For each new site:
- a new non-overlapping subnet is allocated
- the same segmentation principles apply
- VPN routing and DNS forwarding are extended

This ensures a consistent and reusable architectural baseline.

---

# Bastion Host Architecture

### Role and Purpose

The bastion host acts as the **single controlled entry point** for all administrative access to the infrastructure.

Its primary goals are to:
- provide secure external access without exposing internal networks
- centralize authentication, authorization, and logging
- enforce least privilege access
- reduce the attack surface of the on-premise site

The bastion host is a mandatory hop for all administrative operations.

### Placement and Justification

The bastion host is deployed on **Site 2 (Remote / Cloud)**.

This placement is intentional and aligned with the project objectives:
- Site 2 is designed as the security and control layer
- External access is limited to the remote site only
- The on-premise site (Site 1) remains fully isolated from the WAN

This design ensures that a compromise of the bastion does not directly expose internal workloads and allows centralized control of access policies.

### Authentication and Authorization

Authentication to the bastion host is strictly enforced:

- SSH **key-based authentication only**
- Password authentication disabled
- Optional MFA can be added at the VPN or SSH layer
- Access restricted to authorized administrator accounts

Authorization policies follow a **role-based model**:
- only admin users are allowed to connect
- access scopes are limited to required targets
- no shared or generic accounts

### Allowed Traffic Flows

**Inbound traffic:**
- SSH (TCP 22) from VPN clients only

**Outbound traffic:**
- SSH to internal resources on Site 1 (via VPN)
- SSH to monitoring and operational services
- No direct internet access

All other traffic is explicitly denied by firewall rules.

### Logging, Auditing, and Monitoring

All bastion activity is fully logged:
- SSH session logs
- command execution traces
- authentication attempts

Logs are forwarded to the centralized logging platform (Elasticsearch), enabling:
- auditing of administrative actions
- incident investigation
- detection of abnormal behavior

The bastion host itself is monitored as part of the overall observability stack.

### Firewall Integration and Exposure Control

Firewall rules on Site 2 enforce:
- bastion exposure only through the VPN
- strict filtering of inbound and outbound traffic
- no direct access to Site 1 without passing through the bastion

The bastion integrates with the firewall as a controlled access gateway rather than a general-purpose server.

### Emergency Cut-Off and Recovery Strategy

An emergency cut-off (kill switch) strategy is implemented:
- VPN or SSH access can be blocked at the firewall level
- Internal services remain isolated
- The bastion can be selectively re-enabled for recovery

This approach ensures that emergency isolation does not prevent infrastructure recovery or administrative intervention.

### Scalability and Future Sites

The bastion architecture is designed to scale with additional sites:
- each new site can reuse the same bastion access model
- routing and access rules are extended via VPN
- no changes are required on internal sites

This establishes a reusable and consistent administrative access baseline across the infrastructure.
