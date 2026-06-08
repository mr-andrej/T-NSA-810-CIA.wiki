# Technical Risks

This page makes an attempt at identifying and analysing our project's technical risks. Risks are evaluated based on their likelihood and potential impact on the project's success, with documented mitigation strategies. The methodology used is the popular "risk assessment matrix", featured just below.

---

# Risk Assessment Matrix

| **Likelihood ↓ / Impact →** | **Negligible** | **Minor** | **Moderate** | **Significant** | **Severe** |
|---------------------------|----------------|-----------|--------------|-----------------|------------|
| **Very Likely** | Low-Med | Medium | Med-High | **High** | **High** |
| **Likely** | Low | Low-Med | Medium | Med-High | **High** |
| **Possible** | Low | Low-Med | Medium | Med-High | Med-High |
| **Unlikely** | Low | Low-Med | Low-Med | Medium | Med-High |
| **Very Unlikely** | Low | Low | Low-Med | Medium | Medium |

---

## Risk Level Legend

| Risk Level | Color Code | Action Required |
|------------|------------|-----------------|
| **Low** | 🟢 Green | **Awareness only** - Monitor periodically, no immediate action needed |
| **Low-Med** | 🟡 Yellow-Green | **Monitor and plan** - Track regularly, prepare contingency plans |
| **Medium** | 🟡 Yellow | **Monitor and plan** - Active tracking, mitigation planning required |
| **Med-High** | 🟠 Orange | **Requires active mitigation** - Implement mitigation strategies, monitor closely |
| **High** | 🔴 Red | **Immediate attention required** - Priority mitigation, escalate to stakeholders |

**Note:** Risk levels are calculated as: **Likelihood × Impact = Risk Level**

All risks should be reviewed before each follow-up and updated as the project evolves.


## Infrastructure and Virtualization Risks

### R-001: Proxmox 3-VM Constraint Violation

**Category:** Architecture  
**Likelihood:** Medium  
**Impact:** Critical  
**Risk Level:** High

**Description:**  
Exceeding the hard limit of 3 VMs per Proxmox site would violate project requirements and potentially require architectural redesign late in the project.

**Impact:**
- Project rejection during evaluation
- Last-minute architectural changes
- Delivery delays
- Loss of work on over-allocated services

**Mitigation Strategy:**
- Maintain a strict VM allocation plan documented in the Wiki
- Consolidate services where architecturally sound (e.g., NetBox + JUNKyard on same VM)
- Review VM count before deploying each new component
- Use containers (LXC) within VMs if additional isolation is needed without increasing VM count
- Document VM allocation in infrastructure diagram and architecture sections

**Fallback:**
- If additional services are required, evaluate service consolidation options
- Consider lightweight alternatives that can coexist on existing VMs
- Prioritize core requirements over bonus features if VM count becomes limiting

---

### R-002: Proxmox Hardware Resource Exhaustion

**Category:** Infrastructure  
**Likelihood:** Medium  
**Impact:** High  
**Risk Level:** High

**Description:**  
Limited physical resources (CPU, RAM, storage) on Proxmox hosts could prevent deployment of required services or cause performance degradation.

**Impact:**
- VMs unable to start or perform adequately
- Service instability
- Monitoring and logging failures
- Inability to complete project deliverables

**Mitigation Strategy:**
- Assess Proxmox host resources before VM deployment
- Define minimum resource requirements for each VM early
- Monitor resource usage throughout deployment
- Optimize VM resource allocation (avoid over-provisioning)
- Use lightweight alternatives where possible (e.g., Alpine Linux base images)
- Document resource allocation in VM deployment procedures

**Fallback:**
- Reduce resource allocation for non-critical services
- JUNKyard is lightweight (~95MB RAM) and should not be a bottleneck; disable resource-intensive features in other services first
- Prioritize core functionality over monitoring/observability if resources are severely constrained

---

### R-003: Proxmox Configuration Drift Between Sites

**Category:** Operations  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Manual configuration differences between Site 1 and Site 2 Proxmox installations could lead to inconsistent behavior, deployment issues, or troubleshooting difficulties.

**Impact:**
- Different behavior across sites
- Failed VM migrations or replication
- Difficult troubleshooting
- Inconsistent disaster recovery procedures

**Mitigation Strategy:**
- Document Proxmox installation and configuration procedures thoroughly
- Use identical installation steps for both sites
- Maintain configuration as code where possible (network configs, storage)
- Implement configuration validation checklist
- Version control all Proxmox configuration files in Git

**Fallback:**
- Maintain detailed documentation of site-specific differences
- Implement manual verification procedures before critical operations
- Use scripted health checks to detect drift

---

## Network and VPN Risks

### R-004: IP Address Space Collision

**Category:** Network Design  
**Likelihood:** Low  
**Impact:** Critical  
**Risk Level:** High

**Description:**  
Overlapping IP address spaces between sites or with future sites would break routing, cause connectivity failures, and require network redesign.

**Impact:**
- Complete routing failure between affected sites
- Service unavailability
- Major architectural rework required
- Delays in onboarding additional sites

**Mitigation Strategy:**
- Maintain centralized IP address allocation plan in NetBox IPAM from project start
- Reserve non-overlapping /24 subnets for each site and role
- Document addressing convention clearly (e.g., `10.x.y.0/24` where x = site number)
- Validate new subnet allocations against existing ranges before deployment
- Use NetBox as the single source of truth for all addressing

**Fallback:**
- If overlap is detected, renumber the affected site immediately
- Use NAT as temporary workaround while renumbering (not recommended long-term)
- Document the renumbering procedure as part of disaster recovery

---

### R-005: Site-to-Site VPN Tunnel Failure

**Category:** VPN / Connectivity  
**Likelihood:** Medium  
**Impact:** Critical  
**Risk Level:** Critical

**Description:**  
VPN tunnel failure between Site 1 and Site 2 would sever all inter-site connectivity, preventing administration, monitoring, and access to internal services. This also directly breaks log forwarding from S1-APP, S1-DB, and S1-FW to the JUNKyard server on S2-MT.

**Impact:**
- Complete loss of administrative access to Site 1
- Monitoring and logging failures — S1 VMs cannot forward logs to S2-MT
- Service unavailability for internal applications
- Emergency cut-off may be impossible to reverse remotely

**Mitigation Strategy:**
- Implement VPN health monitoring with alerts
- Configure automatic tunnel reconnection (OpenVPN restart on failure)
- Document VPN troubleshooting procedures thoroughly
- Maintain out-of-band access to Site 1 (e.g., local console access)
- Test VPN failover and recovery procedures during deployment
- Log VPN status and tunnel metrics to JUNKyard

**Fallback:**
- Establish emergency local console access procedures for Site 1
- Document manual VPN restart procedures accessible without VPN access
- Consider secondary VPN tunnel as bonus enhancement if resources allow
- Maintain VPN configuration backups on both sites

---

### R-006: VPN Certificate Expiration or Loss

**Category:** VPN / Security  
**Likelihood:** Low  
**Impact:** High  
**Risk Level:** Medium

**Description:**  
Loss or expiration of VPN certificates would prevent VPN establishment and break inter-site connectivity.

**Impact:**
- VPN tunnel failure
- Loss of administrative access
- Service outages including log forwarding from Site 1
- Emergency recovery required

**Mitigation Strategy:**
- Generate certificates with sufficient validity period (e.g., 5 years for project scope)
- Securely backup all certificates, keys, and CA materials in credential vault
- Document certificate generation and renewal procedures
- Set calendar reminders for certificate expiration (if using short-lived certs)
- Store certificates in version control (encrypted) as part of IaC

**Fallback:**
- Maintain certificate regeneration procedures in disaster recovery documentation
- Store backup certificates and CA on both sites
- Document emergency certificate replacement procedure

---

### R-007: DNS Forwarding Misconfiguration

**Category:** Network Services  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Incorrect DNS forwarding configuration could prevent internal name resolution across sites, causing service discovery failures.

**Impact:**
- Services unable to resolve internal hostnames
- Increased operational complexity (IP addresses only)
- Application failures if they rely on DNS
- Difficult troubleshooting

**Mitigation Strategy:**
- Document DNS forwarding configuration clearly (pfSense forwarder settings)
- Test DNS resolution from both sites during VPN setup
- Use consistent internal domain naming (e.g., `.internal`)
- Configure explicit DNS forwarders in pfSense
- Monitor DNS query success/failure rates

**Fallback:**
- Maintain `/etc/hosts` files on critical VMs as backup
- Document IP addresses for all services in Wiki
- Use IP-based connectivity where DNS fails
- JUNKyard uses IP-based hostmap as fallback for pfSense sources, so logging is not DNS-dependent

---

## Security and Firewall Risks

### R-008: pfSense Misconfiguration Leading to Exposure

**Category:** Security / Firewall  
**Likelihood:** Medium  
**Impact:** Critical  
**Risk Level:** Critical

**Description:**  
Incorrect pfSense firewall rules could expose internal services to the WAN, create unauthorized lateral movement paths, or block legitimate administrative access. This also directly affects log forwarding, as inter-VLAN and inter-site syslog traffic requires specific allow rules on both pfSense instances.

**Impact:**
- Unauthorized access to internal services
- Data breach or service compromise
- Compliance violations
- Complete loss of administrative access (if rules block bastion)
- Log forwarding silently broken without obvious error

**Mitigation Strategy:**
- Implement deny-by-default rule philosophy
- Document all firewall rules with justification in Wiki (see JUNKyard wiki for required syslog rules)
- Test each rule individually during deployment
- Peer-review firewall configurations before deployment
- Maintain firewall rule version control in Git
- Test emergency cut-off and recovery procedures
- Use pfSense GUI rule ordering to ensure explicit denies at end
- Validate log forwarding after any firewall change with `nc -zv 192.168.20.1 5514`

**Fallback:**
- Maintain console access to pfSense for emergency rule changes
- Document rule rollback procedures
- Keep backup of known-good pfSense configuration
- Test recovery from "locked out" scenario during deployment phase

---

### R-009: nftables Firewall Complexity on Site 1

**Category:** Security / Firewall  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Managing individual nftables firewalls on each Site 1 VM adds complexity and increases risk of misconfigurations or inconsistent security policies.

**Impact:**
- Inconsistent security posture across VMs
- Difficult to maintain and audit rules
- Potential for VM lockout during configuration
- Time-consuming deployment and testing

**Mitigation Strategy:**
- Create reusable nftables rule templates
- Document standard rule sets for each VM role
- Use Ansible or scripts to deploy consistent configurations
- Version control all nftables configurations
- Test rules locally before applying to production VMs
- Implement automated rule validation

**Fallback:**
- Simplify to minimal rule sets (SSH + required service ports only)
- Accept reduced internal segmentation if complexity becomes blocking
- Document manual verification procedures

---

### R-010: Bastion Host Compromise

**Category:** Security / Access Control  
**Likelihood:** Low  
**Impact:** Critical  
**Risk Level:** High

**Description:**  
Compromise of the bastion host would provide attackers with a controlled entry point into the entire infrastructure.

**Impact:**
- Potential access to all internal systems
- Lateral movement across sites
- Data breach
- Loss of audit trail integrity

**Mitigation Strategy:**
- Harden bastion host (minimal packages, regular updates)
- Enforce SSH key-based authentication only
- Implement comprehensive logging of all bastion activity
- Forward bastion logs to JUNKyard immediately
- Restrict bastion outbound access to only required targets
- Monitor bastion for suspicious activity (failed auth, unusual commands) via JUNKyard dashboard
- Consider MFA for bastion access (bonus enhancement)
- Regular security audits of bastion configuration

**Fallback:**
- Emergency cut-off can isolate bastion at firewall level
- Rebuild bastion from clean image if compromised
- Maintain forensic procedures in incident response documentation

---

### R-011: Emergency Cut-Off Prevents Recovery

**Category:** Security / Operations  
**Likelihood:** Low  
**Impact:** Critical  
**Risk Level:** Medium

**Description:**  
Poorly designed emergency cut-off (kill switch) could completely lock administrators out of the infrastructure, preventing recovery and remediation.

**Impact:**
- Complete loss of administrative access
- Inability to reverse emergency isolation
- Extended service outages
- Requires physical/console access to recover

**Mitigation Strategy:**
- Design kill switch to preserve pfSense management access
- Maintain out-of-band access to critical components (console, IPMI)
- Test kill switch activation and recovery procedures thoroughly
- Document recovery procedures accessible without network access
- Use staged kill switch (VPN first, then routing, preserve management)
- Never block local console access to pfSense

**Fallback:**
- Maintain physical/console access procedures for Site 2
- Document manual recovery steps in offline documentation
- Keep pfSense configuration backups on removable media

---

## IPAM and Automation Risks

### R-012: NetBox IPAM Synchronization Failure

**Category:** IPAM / Automation  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Failure to keep NetBox IPAM synchronized with actual infrastructure could lead to incorrect documentation, IP conflicts, or failed automation.

**Impact:**
- IPAM becomes unreliable as source of truth
- Manual IP management reverts to spreadsheets
- Increased risk of IP address collisions
- Failed automation that relies on IPAM data

**Mitigation Strategy:**
- Define clear IPAM update procedures in documentation
- Automate IPAM updates where possible (scripted IP registration)
- Implement regular IPAM audit procedures
- Use NetBox API for programmatic updates
- Document manual IPAM update workflows for each deployment
- Validate IPAM data against actual configuration periodically

**Fallback:**
- Maintain parallel documentation in Wiki as backup
- Accept manual IPAM management for project scope
- Implement IPAM validation scripts to detect drift

---

### R-013: NetBox Service Unavailability

**Category:** IPAM  
**Likelihood:** Low  
**Impact:** Medium  
**Risk Level:** Low

**Description:**  
NetBox service failure would prevent IPAM access and could block deployment activities if IPAM is required for automation.

**Impact:**
- Temporary inability to reference IP addressing
- Blocked automation workflows
- Operational delays

**Mitigation Strategy:**
- Monitor NetBox service health
- Implement NetBox service restart procedures
- Backup NetBox database regularly
- Document NetBox disaster recovery procedures
- Maintain offline copy of critical IPAM data (subnet allocations)

**Fallback:**
- Use Wiki documentation as temporary reference
- Continue deployment with manual IP management
- Restore NetBox from backup if service fails

---

## Observability and Monitoring Risks

### R-014: JUNKyard Resource Exhaustion or Database Corruption

**Category:** Observability  
**Likelihood:** Low  
**Impact:** Medium  
**Risk Level:** Low-Med

**Description:**  
JUNKyard stores logs in a SQLite database on S2-MT. Excessive log volume, long retention periods, or disk exhaustion could degrade performance or corrupt the database, causing loss of recent logs and monitoring unavailability.

**Impact:**
- Loss of recent logs and audit trail
- JUNKyard service degradation or crash
- Monitoring unavailability
- Disk exhaustion on S2-MT affecting other services

**Mitigation Strategy:**
- Configure appropriate log retention (currently set to 30 days — reduce if disk becomes an issue)
- Monitor S2-MT disk usage proactively: `df -h /var/lib/junkyard`
- JUNKyard uses SQLite WAL mode for safer concurrent writes
- Periodically verify database integrity: `sqlite3 /var/lib/junkyard/logs.db "PRAGMA integrity_check;"`
- Reduce noisy log sources (e.g., pfSense firewall block events) if volume becomes excessive

**Fallback:**
- Reduce retention to minimum (e.g., 7 days) to free disk space
- Rebuild database from scratch if corrupted (local VM logs preserved as backup):
  ```bash
  sudo systemctl stop junkyard.service
  sudo cp /var/lib/junkyard/logs.db /var/lib/junkyard/logs.db.bak
  sudo rm /var/lib/junkyard/logs.db
  sudo systemctl start junkyard.service
  ```
- Accept temporary gaps in central logging during recovery

---

### R-015: Log Forwarding Failure

**Category:** Observability  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Failure of log forwarding mechanisms (rsyslog on Linux VMs, pfSense remote syslog) would prevent centralized logging and break observability. This can be caused by firewall rule changes, VPN issues, or rsyslog misconfiguration.

**Impact:**
- Loss of centralized audit trail
- Inability to detect security incidents
- Difficult troubleshooting
- Non-compliance with monitoring requirements

**Mitigation Strategy:**
- Monitor log ingestion rates via JUNKyard web UI (`http://192.168.20.1:8080`)
- Verify connections are ESTABLISHED on source VMs: `sudo netstat -tn | grep 5514`
- After any pfSense firewall change, validate connectivity: `nc -zv 192.168.20.1 5514`
- Keep rsyslog config minimal and version-controlled (`/etc/rsyslog.d/99-junkyard.conf`)
- Document log forwarding troubleshooting procedures in JUNKyard wiki
- Maintain local logs on VMs as backup (with rotation)

**Fallback:**
- Manually review local logs on VMs if central logging fails: `journalctl -f`
- Restart rsyslog as first troubleshooting step: `sudo systemctl restart rsyslog`
- Accept temporary gaps in central logging during recovery

---

## Scalability and Future Growth Risks

### R-016: Non-Scalable Addressing or Routing Conventions

**Category:** Architecture / Scalability  
**Likelihood:** Low  
**Impact:** High  
**Risk Level:** Medium

**Description:**  
Poorly chosen IP addressing or routing conventions could prevent integration of additional sites without renumbering or architectural changes.

**Impact:**
- Unable to add future sites without rework
- Project fails scalability requirement
- Additional sites require non-standard configurations

**Mitigation Strategy:**
- Define scalable addressing convention early (e.g., `10.site_id.0.0/16` or `/24` per site)
- Reserve address space for future sites in NetBox
- Document addressing and routing conventions clearly
- Design VPN routing to support additional spokes
- Test architectural scalability during design validation

**Fallback:**
- Accept architectural limitations for project scope (2 sites only)
- Document renumbering procedure for future expansion
- Use NAT or address translation as workaround (not recommended)

---

### R-017: Hub-and-Spoke VPN Performance Bottleneck

**Category:** VPN / Scalability  
**Likelihood:** Low  
**Impact:** Medium  
**Risk Level:** Low

**Description:**  
Using Site 2 as the central VPN hub could create a performance bottleneck if many additional sites are added in the future.

**Impact:**
- Degraded VPN performance
- Increased latency between sites
- Scalability limitations

**Mitigation Strategy:**
- Document VPN hub capacity limitations
- Monitor VPN throughput and latency
- Design for current requirements (2 sites) with awareness of limitation
- Document alternative VPN topologies (partial mesh) for future consideration

**Fallback:**
- Accept hub-and-spoke for project scope
- Plan for VPN topology migration if additional sites are added
- Consider VPN performance optimization (compression, tuning)

---

## Infrastructure as Code and Automation Risks

### R-018: Over-Engineering with Terraform/Ansible

**Category:** Automation / IaC  
**Likelihood:** Medium  
**Impact:** Medium  
**Risk Level:** Medium

**Description:**  
Attempting to automate everything with Terraform/Ansible could consume excessive time, exceed the 3-VM constraint, or introduce complexity that delays delivery.

**Impact:**
- Delayed deployment
- Increased debugging time
- Failed automation requiring manual intervention
- Reduced time for core requirements

**Mitigation Strategy:**
- Evaluate automation ROI before implementation (EPIC 1)
- Prioritize automation for repetitive or error-prone tasks only
- Accept manual deployment where automation complexity is high
- Document decision to reject full IaC if appropriate
- Focus on "Infrastructure as Code" for critical configs (firewall rules, VPN)
- Use Ansible for lightweight VM configuration, not full orchestration

**Fallback:**
- Reduce automation scope to version-controlled config files only
- Accept manual deployment with documented runbooks
- Focus on reproducibility through documentation rather than full automation

---

### R-019: Credential Management Complexity

**Category:** Security / Secrets Management  
**Likelihood:** Medium  
**Impact:** High  
**Risk Level:** High

**Description:**  
Managing secrets (VPN keys, SSH keys, API tokens, passwords) without a proper vault could lead to exposure in Git or documentation.

**Impact:**
- Credential leakage in version control
- Security compliance failure
- Unauthorized access if credentials are compromised
- Project rejection during evaluation

**Mitigation Strategy:**
- Never commit plaintext credentials to Git
- Use `.gitignore` for all credential files
- Deploy credential vault (HashiCorp Vault or encrypted password manager)
- Use temporary secrets during early phases with documented rotation plan
- Implement pre-commit hooks to detect accidental credential commits
- Document credential management procedures clearly

**Fallback:**
- Use encrypted files (e.g., Ansible Vault, GPG) if full vault is not feasible
- Maintain credentials in separate, encrypted repository
- Document credential storage location securely

---

## Operational and Project Management Risks

### R-020: Inadequate Documentation

**Category:** Operations / Project Management  
**Likelihood:** High  
**Impact:** Critical  
**Risk Level:** Critical

**Description:**  
Insufficient or unclear documentation would make the infrastructure impossible to rebuild, troubleshoot, or evaluate, resulting in project failure.

**Impact:**
- Unable to demonstrate reproducibility
- Failed disaster recovery testing
- Difficult knowledge transfer
- Project rejection during evaluation

**Mitigation Strategy:**
- Prioritize documentation throughout all sprints (not just at the end)
- Use GitHub Wiki for all architectural and procedural documentation
- Include screenshots and diagrams in all deliverables
- Document "why" decisions were made, not just "what" was done
- Peer-review documentation for clarity and completeness
- Test runbooks by executing procedures from documentation

**Fallback:**
- Allocate final sprint time exclusively for documentation gaps
- Use artifacts (configs, diagrams) to reconstruct missing documentation
- Accept reduced documentation quality for lower-priority features

---

### R-021: Scope Creep and Bonus Feature Distraction

**Category:** Project Management  
**Likelihood:** High  
**Impact:** Medium  
**Risk Level:** High

**Description:**  
Attempting to implement all bonus features (CI/CD, advanced monitoring, multi-site readiness) could delay core deliverables and risk project failure.

**Impact:**
- Core requirements incomplete
- Missed deadlines
- Lower quality deliverables
- Project failure

**Mitigation Strategy:**
- Clearly prioritize core requirements over bonus features
- Implement bonus features only after core deliverables are complete
- Use GitHub milestones to track core vs. bonus work
- Accept "good enough" for non-critical features
- Timebox bonus feature work strictly

**Fallback:**
- Cut all bonus features if core delivery is at risk
- Document bonus features as "future enhancements" instead
- Deliver functional core infrastructure without advanced features

---

### R-022: Technical Blocker Not Escalated

**Category:** Project Management  
**Likelihood:** Medium  
**Impact:** High  
**Risk Level:** High

**Description:**  
Failure to identify and escalate technical blockers early could result in last-minute discovery of insurmountable issues.

**Impact:**
- Late-stage architectural changes
- Missed deadlines
- Failed deliverables
- Stress and poor quality work

**Mitigation Strategy:**
- Document blockers immediately in GitHub issues with "blocker" label
- Report blockers proactively during follow-ups
- Maintain blocker tracking section in Wiki
- Escalate to instructors/mentors as soon as blocker is identified
- Include blocker resolution in Gantt chart as explicit tasks

**Fallback:**
- Implement workaround solutions if blocker cannot be resolved
- Adjust architecture to avoid blocked areas
- Document known limitations and justification

---

## Risk Classification by Level

### 🔴 Critical Risks (Immediate Attention Required)
- R-005: Site-to-Site VPN Tunnel Failure
- R-008: pfSense Misconfiguration Leading to Exposure
- R-020: Inadequate Documentation

### 🟠 High Priority Risks (Requires Active Mitigation)
- R-001: Proxmox 3-VM Constraint Violation
- R-002: Proxmox Hardware Resource Exhaustion
- R-004: IP Address Space Collision
- R-010: Bastion Host Compromise
- R-019: Credential Management Complexity
- R-021: Scope Creep and Bonus Feature Distraction
- R-022: Technical Blocker Not Escalated

### 🟡 Medium Priority Risks (Monitor and Plan)
- R-003: Proxmox Configuration Drift Between Sites
- R-006: VPN Certificate Expiration or Loss
- R-007: DNS Forwarding Misconfiguration
- R-009: nftables Firewall Complexity on Site 1
- R-011: Emergency Cut-Off Prevents Recovery
- R-012: NetBox IPAM Synchronization Failure
- R-015: Log Forwarding Failure
- R-016: Non-Scalable Addressing or Routing Conventions
- R-018: Over-Engineering with Terraform/Ansible

### 🟢 Low Priority Risks (Awareness Only)
- R-013: NetBox Service Unavailability
- R-014: JUNKyard Resource Exhaustion or Database Corruption
- R-017: Hub-and-Spoke VPN Performance Bottleneck

---

## Summary of Critical and High Risks

| Risk ID | Risk Name | Level | Primary Mitigation |
|---------|-----------|-------|-------------------|
| R-001 | Proxmox 3-VM Constraint Violation | High | Strict VM allocation tracking |
| R-002 | Proxmox Resource Exhaustion | High | Pre-deployment resource assessment |
| R-004 | IP Address Space Collision | High | Centralized IPAM from project start |
| R-005 | Site-to-Site VPN Tunnel Failure | **Critical** | VPN health monitoring + out-of-band access |
| R-008 | pfSense Misconfiguration | **Critical** | Deny-by-default rules + thorough testing |
| R-010 | Bastion Host Compromise | High | Hardening + comprehensive logging via JUNKyard |
| R-019 | Credential Management Complexity | High | Never commit plaintext + vault deployment |
| R-020 | Inadequate Documentation | **Critical** | Continuous documentation + peer review |
| R-021 | Scope Creep and Bonus Features | High | Strict prioritization of core requirements |
| R-022 | Technical Blocker Not Escalated | High | Proactive blocker reporting |

---

## Risk Review Process

This risk register should be reviewed and updated:
- Before each follow-up presentation
- When new blockers are identified
- After major architectural decisions
- During post-implementation retrospectives

All team members are responsible for identifying new risks and updating mitigation strategies as the project evolves.
