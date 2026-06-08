## Introduction

This project, **T-NSA-810-CIA**, is part of the EPITECH curriculum for the Cloud Infrastructure Architects team. It involves designing, deploying, and securing a hybrid infrastructure consisting of two Proxmox sites (one on-premises and one remote), along with essential services such as VPN, firewalls, IPAM, and observability tools. The architecture is designed to be scalable, allowing for the easy integration of additional sites in the future.
As a simulated client request, the focus is on creating a secure, functional, and well-documented setup that emphasizes traffic separation, least privilege principles, and robust recovery strategies.

### Goals

The primary objectives are:

* Deploy a hybrid infrastructure: Proxmox Site 1 (on-prem) + Proxmox Site 2 (remote).
* Establish a secure site-to-site interconnection via VPN (using OpenVPN).
* Implement firewalls (pfSense) on both sides, including an emergency cut-off (kill switch) capability that allows for recovery.
* Set up a bastion host for secure external access to the remote site.
* Automate IP management with an IPAM tool (NetBox) and ensure it remains up-to-date.
* Centralize logs and implement observability using JUNKyard for monitoring and analysis.
* Publish a website accessible only from the internal network.
* Create an architectural baseline that supports the addition of more sites over time.

### Survival Tips

* Traffic Separation: Separate admin, user, and service traffic; apply least privilege access.
* Emergency Cut-Off: Develop a kill switch strategy that isolates sites without hindering recovery.
* Documentation: Focus on rebuild instructions (automation scripts + procedures), not just descriptions of the current state.

### Core Stack Technologies

* **Private Cloud:** Proxmox VE – A bare-metal virtualization solution (ISO-based installation) for hosting VMs on each site.
* **VPN:** OpenVPN – For creating encrypted site-to-site VPNs to secure interconnections and enable remote access.
* **IPAM:** NetBox – Serves as the network source of truth (IPAM/DCIM) with an API for documenting and automating IP addresses, prefixes, and devices.
* **Observability:** JUNKyard – For centralizing, searching, and analyzing logs (and potentially metrics) to support monitoring and investigations.
* **Firewall:** pfSense (FreeBSD-based) – Acts as a router/firewall to filter traffic and minimize exposure.

All technologies must beactively supported, maintained, and updated by their respective communities.

### Expectations and Constraints

#### Client Expectations

* 1 on-prem site + 1 remote site.
* Site-to-site VPN interconnection.
* Firewalls on both sides to limit exposure.
* Emergency disconnection capability.
* Automatically updated IPAM.
* External access to the remote site via a bastion host.
* Infrastructure-wide monitoring.
* DNS forwarding between sites.
* Scalable architecture for future site integrations.

### Technical Constraints

1. Maximum of 3 VMs per Proxmox site.
1. Stacks must be community-supported and actively maintained.

### Infrastructure Diagram Requirements
At a minimum, the diagram must illustrate:

1. The two sites (S1/S2) and their networks (LAN/DMZ/Admin if segmented).
1. VPN termination points, routed subnets, and encryption.
1. Control points (firewalls and key rules).
1. Bastion host (allowed flows, authentication, logging).
1. JUNKyard (centralised logging)
1. NetBox(locations, access controls, flows).
1. DNS forwarding (forwarders, zones, resolution).

## Deliverables
The project follows a phased approach (using [milestones](https://github.com/mr-andrej/T-NSA-810-CIA/milestones?sort=due_date&direction=asc)) with specific follow-ups: 

### Follow-up 1: Scoping

* Initial technology exploration.
* Reporting of technical blockers.
* Setup of GitOps repositories (grant permissions to instructors/mentors).
* Gantt chart of project phases.
* Task breakdown into tickets (backlog).
* List of tickets for the next follow-up.
* Infrastructure diagram for validation.

### Follow-up 2: First Building Blocks

* First infrastructure components deployed.
* Updated Gantt chart and ticketing.
* Reporting of technical blockers.
* List of tickets for the next follow-up.

### Follow-up 3: Beta

* Infrastructure + application stack in beta version.
* Updated Gantt chart and ticketing.
* List of final technology choices.
* Reporting of technical blockers.

### Keynote: Final Delivery

* Detailed technical document (including screenshots).
* Source-controlled code: Network configurations + logs.
* Secure credential store (e.g., vault, password manager, or encryption).
* Final infrastructure diagram.
* Disaster recovery documentation (DRP/runbook).

### Evaluation Criteria

1. Functionality and robustness of the infrastructure.
1. Code quality and readability.
1. Security and effectiveness of firewall configurations.
1. Relevance of analyses performed via JUNKyard.
1. Justification of technical choices.

### Bonus Features

* CI/CD Integration: For IaC linting, tests, and deployments.
* "Golden Paths": Reusable templates for VMs, rules, IPAM, and logs.
* Advanced Monitoring: Dashboards, alerting, and log parsing.
* Multi-Site Readiness: Standardized addressing conventions + onboarding process for a third site.

### Project Approach

* Adopt a project-oriented methodology: Planning, ticketing, and risk/blocker tracking.
* Deploy as many resources as possible using Infrastructure as Code (IaC).
* Ensure clear, usable, and reproducible documentation, including runbooks and diagrams.

This Wiki page serves as the central context reference. For discussions, refer to the [General Discussions thread](https://github.com/mr-andrej/T-NSA-810-CIA/discussions/11). Contributions to improve this page are welcome!