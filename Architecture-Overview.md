# Global Infrastructure Diagram

This diagram represents the consolidated view of the hybrid infrastructure architecture and brings together all design decisions validated in previous tickets.

It serves as the reference diagram for **Follow-up 1 validation**.

[Open original diagram format](https://drive.google.com/file/d/1119HAxnBc6-WvZoBgFGuCiQzV4mQnV9I/view?usp=sharing)
<br/><br/>
<img width="1200" height="550" alt="Infrastructure drawio (9)" src="https://github.com/user-attachments/assets/e1190c21-bf69-4e83-8ec7-53d5aa37c574" />

### Diagram Overview

The infrastructure is composed of two sites:

- **Site 1 – On-Premises**
  - Hosts internal workloads and data
  - Fully isolated from direct WAN access
  - Protected by host-based firewalls (nftables)

- **Site 2 – Remote / Cloud**
  - Acts as the security, access, and control layer
  - Hosts firewall, VPN termination, bastion, and observability services
  - Serves as the central hub for current and future sites

All administrative and service access is restricted to authenticated VPN clients.

### Key Architectural Elements Shown

The diagram includes and highlights:

- Site separation and network boundaries
- LAN and Admin network segmentation
- Site-to-site VPN tunnels and routed subnets
- pfSense firewalls as primary control points
- Bastion host as the single administrative entry point
- Monitoring and logging services (NetBox, Elasticsearch)
- DNS forwarding via pfSense
- Emergency cut-off (kill switch) mechanisms

Traffic flows, allowed ports, and security restrictions are explicitly annotated.

### Design Principles Illustrated

The diagram reflects the following principles:

- **Least privilege**: only required flows are allowed
- **Traffic separation**: admin, service, and monitoring traffic are isolated
- **Deny-by-default**: enforced at firewall and VM level
- **No direct WAN exposure**: internal services are never publicly accessible
- **Recovery-friendly isolation**: emergency cut-off without administrative lockout

The absence of a public DMZ is intentional and justified by the lack of publicly exposed services.

### Scalability and Extensibility

The architecture is designed to scale:

- Site 2 operates as a hub in a hub-and-spoke VPN model
- Additional sites can be added without modifying existing ones
- Network addressing and routing conventions are reusable
- Control points remain centralized and auditable

Visual space is intentionally preserved in the diagram to support future site integration.

### References to Detailed Documentation

This diagram is complemented by the following architecture sections:
- Proxmox VE – Virtualization Layer
- Network Segmentation and Addressing
- Bastion Host Architecture
- Key Control Points and Security Rules
- VPN Architecture – OpenVPN

Each section provides detailed rationale and configuration examples.

### Diagram Files and Review Process

The diagram is created using **Draw.io** and provided in the following formats:
- Editable source file via [this link](https://drive.google.com/file/d/1119HAxnBc6-WvZoBgFGuCiQzV4mQnV9I/view?usp=sharing)
- Exported image (`.png` / `.pdf`) for review and submission

Any feedback received during Follow-up 1 can be incorporated without reworking the architecture from scratch.

### Known Assumptions and Risks

- No public services are exposed at this stage
- VPN availability is critical for administration
- Key and certificate management must be monitored closely

These points are documented and mitigated in the corresponding architecture sections.

---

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

---

# Key Control Points and Security Rules

This section identifies the primary security control points of the infrastructure and documents the core traffic rules enforced across both sites.  
The objective is to apply **least privilege**, strict **traffic separation**, and provide an **emergency cut-off mechanism** without preventing recovery.

### Primary Control Points

#### Site 2 – Perimeter Firewall (pfSense)

The pfSense virtual machine on Site 2 acts as the main security enforcement point for the entire infrastructure.

Responsibilities:
- VPN termination (site-to-site and admin access)
- Ingress and egress traffic filtering
- DNS forwarding between sites
- Emergency cut-off (kill switch) enforcement

pfSense is the only component exposed to external networks.

#### Site 1 – Host-Based Firewalls (nftables)

Site 1 does not expose any services directly to the WAN.

Each virtual machine enforces:
- a local nftables firewall
- deny-by-default policies
- explicit allow rules for required internal services only

This ensures internal segmentation even if perimeter controls are bypassed.

### VPN and Routing Control

A site-to-site VPN connects Site 1 and Site 2.

Rules enforced:
- only routed subnets are reachable through the tunnel
- no full-mesh or wildcard routing
- DNS queries are forwarded through pfSense to ensure consistent resolution

Admin access is only possible through VPN authentication.

### Bastion Host as a Controlled Access Point

The bastion host on Site 2 is the **single administrative entry point** to internal resources.

Allowed inbound traffic:
- SSH (TCP 22) from authenticated VPN clients only

Allowed outbound traffic:
- SSH to Site 1 internal virtual machines
- SSH to monitoring / operations services

Explicitly denied:
- direct internet access
- lateral access to non-administrative networks

All SSH sessions are logged and forwarded to the observability stack.

### Emergency Cut-Off (Kill Switch) Strategy

An emergency cut-off mechanism is implemented at the **firewall level (pfSense)**.

When activated:
- all VPN tunnels can be disabled
- all inter-site routing is blocked
- external access to internal networks is immediately stopped

Recovery remains possible because:
- pfSense management access is preserved
- the bastion host remains reachable for remediation
- rules can be re-enabled manually or via scripted rollback

This strategy allows rapid isolation without locking out administrators.

### Logging and Observability Integration

All critical control points generate logs:
- firewall rule hits and drops (pfSense)
- SSH access and commands (bastion)
- service-level logs (VM firewalls)

Logs are centralized in Elasticsearch, enabling:
- audit trails
- incident investigation
- detection of unauthorized access attempts

### Security Principles Applied

The following principles guide all rule definitions:
- deny-by-default
- least privilege access
- strict separation between admin, user, and service traffic
- no direct WAN exposure of internal services

These rules form a reusable security baseline that supports the integration of additional sites in the future.

---

# VPN Architecture – OpenVPN

This section describes the site-to-site VPN architecture used to securely interconnect Site 1 (on-premises) and Site 2 (remote / cloud).

The VPN design prioritizes security, traffic separation, and scalability while remaining aligned with project constraints.

### VPN Termination and Topology

The VPN is implemented using **OpenVPN** and is terminated on the **pfSense firewall located on Site 2**.

- Site 2 acts as the **central VPN hub**
- Site 1 connects as a routed remote site
- Proxmox VE does not participate in routing or VPN termination

This hub-and-spoke model allows additional sites to be added without modifying existing site configurations.

### Routed Subnets and Traffic Scope

The VPN operates in **routed mode**, not bridged mode.

Advertised subnets include:
- Site 1 LAN: `10.0.1.0/24`
- Site 2 LAN: `192.168.20.0/24`

Only explicitly defined subnets are routed through the VPN:
- no wildcard routes
- no full network exposure
- no lateral access outside defined scopes

This enforces strict traffic separation and least privilege.

### Encryption and Authentication

The VPN configuration follows OpenVPN best practices:

- Encryption: **AES-256**
- Key exchange: TLS with certificates
- Authentication: certificate-based (no shared secrets)
- Perfect Forward Secrecy enabled

Credentials and keys are managed centrally and rotated as part of security operations.

### DNS Forwarding Integration

DNS resolution between sites is handled through **pfSense**:

- Site 1 forwards internal DNS queries through the VPN
- pfSense resolves or forwards queries as needed
- Internal domain names remain consistent across sites

This avoids split-brain DNS scenarios and simplifies service discovery.

### Traffic Separation and Access Control

The VPN strictly separates traffic types:

- administrative traffic (VPN + bastion)
- service-to-service traffic (internal routing)
- monitoring and logging traffic

No application or database traffic is exposed to external networks.
All administrative access must pass through the VPN and the bastion host.

### Monitoring and Observability

VPN health and activity are monitored through:
- OpenVPN status logs
- connection and tunnel metrics
- firewall rule logs on pfSense

Logs are forwarded to the centralized observability stack (Elasticsearch), enabling:
- tunnel availability monitoring
- detection of abnormal connection patterns
- auditing of VPN access events

### Risks and Mitigation Strategies

Identified risks include:
- key compromise
- misconfigured routes
- VPN performance bottlenecks

Mitigations:
- certificate-based authentication with rotation
- minimal routed subnets
- monitoring of tunnel health and throughput
- emergency cut-off mechanism at the firewall level

### Scalability Considerations

The VPN architecture is designed to scale horizontally:
- new sites connect as additional spokes
- Site 2 remains the central control point
- no changes required on existing sites

This ensures consistent security rules and simplified operational management as the infrastructure grows.

### pfSense Syntax Examples

These are sample firewall rules in pf (Packet Filter) syntax, as used in pfSense's underlying config. Add them via the pfSense GUI (Firewall > Rules) or pf.conf. I've shortened descriptions for brevity.

#### 1. Inbound SSH to Bastion (VPN Clients Only)
```
pass in quick on $admin_if proto tcp from $vpn_clients to $bastion_ip port 22 flags S/SA keep state label "Allow SSH to Bastion from VPN"
```
- **Justification**: Limits SSH to VPN sources only (e.g., 192.168.20.0/24), enforcing least privilege.
- **Testability**: Test SSH from VPN IP (succeeds) vs. non-VPN (fails); check logs.
- **Where to add**: "Bastion Host Architecture" > "Allowed Traffic Flows" > "Inbound traffic".

#### 2. Outbound SSH from Bastion (to Site 1 VMs Only)
```
pass out quick on $vpn_tunnel_if proto tcp from $bastion_ip to $site1_lan_net port 22 flags S/SA keep state label "Allow Bastion SSH to Site 1 VMs"
```
- **Justification**: Allows SSH forwarding to Site 1 (e.g., 10.0.1.0/24) via VPN; denies internet/lateral access.
- **Testability**: SSH from bastion to Site 1 (succeeds) vs. external (fails); check states.
- **Where to add**: "Bastion Host Architecture" > "Allowed Traffic Flows" > "Outbound traffic".

#### 3. Deny-by-Default for Admin Network
```
block in quick on $admin_if from any to any label "Deny all non-allowed traffic on Admin Net"
```
- **Justification**: Catch-all block after allows, ensuring deny-by-default.
- **Testability**: Unauthorized traffic (e.g., HTTP) drops; verify in logs.
- **Where to add**: "Key Control Points and Security Rules" > "Site 2 – Perimeter Firewall (pfSense)".

#### 4. Allow Site-to-Site VPN Tunnel (Routed Subnets Only)
```
pass in quick on $wan_if proto udp from $site1_vpn_peer to $pfsense_wan_ip port 1194 keep state label "Allow OpenVPN from Site 1"
pass out quick on $vpn_tunnel_if from $admin_net to $site1_lan_net keep state label "Route Admin to Site 1 LAN"
pass in quick on $vpn_tunnel_if from $site1_lan_net to $admin_net keep state label "Route Site 1 LAN to Admin"
```
- **Justification**: Enables OpenVPN (UDP/1194) and routes only defined subnets; no wildcards.
- **Testability**: Ping across sites (succeeds); non-routed fails; check OpenVPN status.
- **Where to add**: "VPN Architecture – OpenVPN" > "Routed Subnets and Traffic Scope".

#### 5. Emergency Kill Switch (Block VPN/Routing)
```
block in quick on $wan_if proto udp from any to $pfsense_wan_ip port 1194 label "Kill Switch: Block VPN Inbound"
block quick on $vpn_tunnel_if from any to any label "Kill Switch: Block All Tunnel Traffic"
```
- **Justification**: Blocks VPN and tunnels for isolation; recovery via pfSense management.
- **Testability**: Add rules, VPN drops; remove to reconnect; scriptable with pfctl.
- **Where to add**: "Key Control Points and Security Rules" > "Emergency Cut-Off (Kill Switch) Strategy".