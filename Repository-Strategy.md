# Repository Strategy: Mono-Repo Approach

## Executive Summary

The T-NSA-810-CIA project adopts a **mono-repository (mono-repo)** strategy over a multi-repository approach. This decision is based on careful analysis of project scope, team structure, GitOps principles, and long-term maintainability requirements.

**Decision**: Single repository with structured root folders (`/infra`, `/docs`, `/scripts`, `/configs`, `/tests`)

---

## Table of Contents

- [Context and Requirements](#context-and-requirements)
- [Strategy Comparison](#strategy-comparison)
- [Justification for Mono-Repo](#justification-for-mono-repo)
- [Repository Structure](#repository-structure)
- [GitOps Alignment](#gitops-alignment)
- [Trade-offs and Mitigations](#trade-offs-and-mitigations)
- [Future Scalability](#future-scalability)

---

## Context and Requirements

### Project Scope
- **Infrastructure**: 2 Proxmox sites (scalable to 3+)
- **Technical Constraint**: Maximum 3 VMs per site
- **Team Size**: 5 collaborators (Team PAR_14)
- **Timeline**: Academic semester project with 3 follow-ups + final delivery
- **Deliverables**: Infrastructure + documentation + automation + disaster recovery

### Key Considerations
1. **Team Size**: Small, tightly-knit team of 5 collaborators
2. **Project Lifecycle**: Fixed-duration project (semester-based)
3. **Coupling**: High interdependency between infrastructure, docs, and automation
4. **Deployment Model**: Single unified infrastructure deployment
5. **Access Control**: Uniform team access (no separate permission requirements)
6. **CI/CD Maturity**: Evolving from manual to automated deployments

---

## Strategy Comparison

### Option A: Mono-Repository (CHOSEN)

**Structure**:
```
T-NSA-810-CIA/
├── infra/          # All infrastructure code
├── docs/           # All documentation
├── scripts/        # All automation
├── configs/        # All configurations
└── tests/          # All validation
```

**Pros**:
- Single source of truth for entire infrastructure state
- Atomic commits across infrastructure, docs, and automation
- Simplified dependency management (no cross-repo versioning)
- Easier code review (see all changes in one PR)
- Unified CI/CD pipeline
- Lower onboarding friction for new team members
- Simplified Git workflow (one clone, one repo)

**Cons**:
- Repository size grows with all components
- Cannot set granular access controls per component
- Single CI/CD pipeline may become complex

### Option B: Multi-Repository

**Structure**:
```
T-NSA-810-CIA-infra/         # Infrastructure code
T-NSA-810-CIA-docs/          # Documentation
T-NSA-810-CIA-automation/    # Scripts and automation
```

**Pros**:
- Clear separation of concerns
- Granular access control per repository
- Independent CI/CD pipelines
- Separate versioning strategies

**Cons**:
- Synchronization overhead (cross-repo changes)
- Complex dependency management (versioning between repos)
- Fragmented infrastructure state
- More complex onboarding (multiple repos to clone)
- Difficult to ensure consistency (docs vs. actual infra)
- Additional overhead for small team

---

## Justification for Mono-Repo

### 1. **Project Scope and Coupling**

The T-NSA-810-CIA infrastructure components are **tightly coupled**:

- **Infrastructure changes** → require **documentation updates**
- **Firewall rules** → need corresponding **runbook procedures**
- **NetBox automation** → requires **infrastructure deployment** + **monitoring setup**
- **VPN configuration** → impacts **network topology docs** + **disaster recovery**

A mono-repo ensures these changes are **atomically committed** together, maintaining consistency.

**Example**:
```
# Single PR can update all related components
git commit -m "Add Site 3 support"
  - infra/networking/site3-vpn.conf
  - docs/architecture/network-diagram.svg
  - scripts/deployment/deploy-site3.sh
  - docs/runbooks/site3-deployment.md
```

### 2. **Team Structure**

With **5 collaborators** working on a **single infrastructure**:

- Everyone needs access to everything (no access control requirements)
- Team members wear multiple hats (DevOps + Documentation + Security)
- Cross-functional work is the norm, not the exception
- Multi-repo would create unnecessary barriers to collaboration

### 3. **GitOps Principles Alignment**

GitOps requires:
- **Single source of truth**: Mono-repo provides unified state
- **Declarative infrastructure**: All IaC lives in `/infra`
- **Version-controlled everything**: Infra + docs + scripts in one repo
- **Automated synchronization**: Simplified with single pipeline

**GitOps Workflow**:
```
1. Developer commits change → Git repo (mono-repo)
2. CI validates → Entire infrastructure state in one place
3. CD deploys → Single pipeline knows all dependencies
4. Documentation → Always in sync with deployed state
```

### 4. **CI/CD Evolution**

**Current State**: Manual deployments, emerging automation

**Mono-repo benefits**:
- Single GitHub Actions workflow can test everything
- Unified linting (IaC + scripts + docs)
- Integrated validation (test infra changes against docs)
- Progressive automation without multi-repo orchestration

**Example CI/CD Pipeline**:
```yaml
# .github/workflows/validate.yml
name: Validate Infrastructure
on: [pull_request]
jobs:
  terraform-validate:
    - name: Terraform Format Check
      run: terraform fmt -check
    - name: Terraform Validate
      run: terraform validate
    - name: TFLint
      run: tflint
  
  ansible-validate:
    - name: Ansible Syntax Check
      run: ansible-playbook --syntax-check playbooks/*.yml
    - name: Ansible Lint
      run: ansible-lint
    - name: YAML Lint
      run: yamllint .
  
  docs-validate:
    - name: Check Documentation Links
      run: markdown-link-check docs/**/*.md
    
  # All in ONE workflow, ONE repository, ONE context
```

### 5. **Simplified Dependency Management**

**Mono-repo**:
```bash
# One version for entire infrastructure
git tag v1.2.0
# Everything moves together: infra, docs, scripts
```

**Multi-repo** (complex):
```bash
# Version coordination nightmare
T-NSA-810-CIA-infra:     v1.2.0
T-NSA-810-CIA-docs:      v1.1.5  # Out of sync!
T-NSA-810-CIA-automation: v1.3.0  # Ahead of infra!
# Which versions are compatible?
```

### 6. **Disaster Recovery Alignment**

In a disaster scenario, **mono-repo simplifies recovery**:

```bash
# Single clone gets EVERYTHING needed to rebuild
git clone https://github.com/mr-andrej/T-NSA-810-CIA.git
cd T-NSA-810-CIA
./scripts/deployment/disaster-recovery.sh
# Infra code + procedures + automation all present
```

Multi-repo would require cloning 3+ repositories and coordinating versions.

---

## Repository Structure

Our mono-repo follows **GitOps best practices** with clear separation:

```
T-NSA-810-CIA/
│
├── infra/                         # Declarative infrastructure state
│   ├── terraform/                 # Terraform IaC for provisioning
│   │   ├── proxmox/               # Proxmox provider configuration
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── outputs.tf
│   │   ├── modules/               # Reusable Terraform modules
│   │   │   ├── vm/                # VM creation module
│   │   │   ├── network/           # Network configuration module
│   │   │   └── firewall/          # Firewall rule module
│   │   └── environments/          # Environment-specific configs
│   │       ├── site1/
│   │       │   ├── main.tf
│   │       │   └── terraform.tfvars
│   │       └── site2/
│   │           ├── main.tf
│   │           └── terraform.tfvars
│   │
│   ├── ansible/                   # Ansible for configuration management
│   │   ├── playbooks/             # Service deployment playbooks
│   │   │   ├── site-setup.yml     # Complete site setup
│   │   │   ├── vpn-config.yml     # VPN configuration
│   │   │   ├── netbox-deploy.yml  # NetBox deployment
│   │   │   └── elastic-deploy.yml # Elasticsearch setup
│   │   ├── roles/                 # Reusable Ansible roles
│   │   │   ├── common/            # Base system configuration
│   │   │   ├── firewall/          # pfSense configuration
│   │   │   ├── vpn/               # OpenVPN setup
│   │   │   ├── netbox/            # NetBox installation
│   │   │   └── elasticsearch/     # ELK stack
│   │   ├── inventory/             # Dynamic inventory
│   │   │   ├── netbox.yml         # NetBox as inventory source
│   │   │   └── hosts.yml          # Static fallback inventory
│   │   ├── group_vars/            # Group-level variables
│   │   ├── host_vars/             # Host-level variables
│   │   └── ansible.cfg            # Ansible configuration
│   │
│   ├── networking/                # Network configurations
│   │   ├── vpn/                   # OpenVPN configs (managed by Ansible)
│   │   ├── firewall/              # pfSense rules (managed by Ansible)
│   │   └── dns/                   # DNS forwarding configs
│   │
│   └── services/                  # Application-specific configs
│       ├── netbox/                # NetBox configuration files
│       ├── elasticsearch/         # Elasticsearch/Kibana configs
│       └── web/                   # Internal website configs
│
├── docs/                          # Living documentation
│   ├── architecture/              # Architecture diagrams and decisions
│   │   ├── overview.md
│   │   ├── network-topology.drawio
│   ├── runbooks/                  # Operational procedures
│   │   ├── initial-deployment.md
│   │   ├── emergency-cutoff.md
│   │   ├── bastion-access.md
│   │   └── troubleshooting.md
│   └── disaster-recovery/         # DRP documentation
│       ├── drp.md
│       └── recovery-procedures.md
│
├── scripts/                        # Automation and utilities
│   ├── deployment/                # Deployment automation
│   │   ├── bootstrap.sh           # Initial setup
│   │   ├── deploy-site.sh         # Site deployment
│   │   └── disaster-recovery.sh   # DR automation
│   ├── monitoring/                # Health checks and alerts
│   │   ├── check-vpn.sh
│   │   └── check-services.sh
│   └── maintenance/               # Operational scripts
│       ├── backup.sh
│       └── update-netbox.sh
│
├── configs/                        # Static configuration files
│   ├── firewall/                  # pfSense rule exports
│   ├── vpn/                       # OpenVPN client/server configs
│   └── dns/                       # DNS zone files
│
├── tests/                          # Validation and testing
│   ├── integration/               # End-to-end tests
│   │   └── test-vpn-connectivity.sh
│   └── validation/                # Infrastructure validation
│       └── validate-netbox.sh
│
├── .github/                        # GitHub-specific
│   ├── workflows/                 # CI/CD pipelines
│   │   ├── validate.yml
│   │   └── deploy.yml
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── .gitignore                      # Git ignore patterns
├── README.md                       # Project overview
└── CONTRIBUTING.md                 # Contribution guidelines
```

### Design Principles

1. **Declarative State** (`/infra`): All desired infrastructure state
2. **Documentation** (`/docs`): Living documentation alongside code
3. **Automation** (`/scripts`): Runnable, version-controlled automation
4. **Clear Separation**: No mixing of concerns between folders
5. **Self-Documenting**: Structure is intuitive and discoverable

---

## GitOps Alignment

Our mono-repo structure aligns with GitOps core principles:

### 1. Declarative Configuration
- **Location**: `/infra` contains all declarative infrastructure
- **Tools**: 
  - **Terraform**: Infrastructure provisioning (VMs, networks, resources)
  - **Ansible**: Configuration management (services, applications, firewall rules)
- **Format**: HCL (Terraform), YAML (Ansible), configuration files
- **Version Control**: Every change is a Git commit
- **Separation of Concerns**:
  - Terraform manages **infrastructure lifecycle** (create/destroy VMs)
  - Ansible manages **configuration state** (install/configure services)

### 2. Single Source of Truth
- **One Repository**: Complete infrastructure state in one place
- **One Branch**: `main` represents production state
- **One Version**: Git tags mark releases

### 3. Automated Deployment
- **CI/CD**: GitHub Actions in `.github/workflows/`
- **Validation**: Automated testing on every PR
- **Deployment**: Push to `main` triggers deployment

### 4. Continuous Reconciliation
- **Documentation**: Lives with code, stays in sync
- **Audit Trail**: Git history = infrastructure changelog
- **Rollback**: `git revert` = infrastructure rollback

---

## Trade-offs and Mitigations

### Trade-off 1: Repository Size Growth

**Concern**: Mono-repo will grow larger over time

**Mitigations**:
- Use `.gitignore` to exclude build artifacts, logs, secrets
- Store large binaries (ISOs, images) externally
- Use Git LFS for diagrams and documentation images if needed
- Regular cleanup of obsolete branches

**Reality Check**: 
- Project scope is fixed (2-3 sites, max 3 VMs each)
- Academic timeline (one semester)
- Repository size will remain manageable (<100 MB)

### Trade-off 2: No Granular Access Control

**Concern**: Cannot restrict access to specific components

**Mitigations**:
- Team of 5 with uniform access requirements
- Use branch protection rules on `main`
- Require PR reviews for sensitive changes (firewall, VPN)
- Audit trail via Git history

**Reality Check**:
- Everyone needs access to everything
- No compliance requirements for separate access
- Collaboration benefits outweigh control needs

### Trade-off 3: Single CI/CD Pipeline Complexity

**Concern**: One pipeline must handle infra + docs + scripts

**Mitigations**:
- Use GitHub Actions job matrices
- Separate jobs for different validations
- Conditional execution based on changed files
- Progressive enhancement of pipeline

**Example**:
```yaml
# Only run Terraform validation if /infra changed
- name: Validate Terraform
  if: contains(github.event.pull_request.changed_files, 'infra/')
  run: terraform validate
```

---

## Future Scalability

### Adding Site 3 (Bonus Requirement)

**Mono-repo approach**:
```bash
# Add new site in single PR with full IaC
infra/terraform/environments/site3/   # Terraform configs for Site 3
  ├── main.tf                         # VM definitions
  ├── terraform.tfvars                # Site-specific variables
  └── outputs.tf                      # Output values

infra/ansible/playbooks/site3.yml     # Ansible playbook for Site 3
infra/ansible/inventory/site3/        # Inventory for new site

docs/architecture/site3.svg           # Updated diagram
scripts/deployment/deploy-site3.sh    # Deployment automation
docs/runbooks/site3-deploy.md         # Documentation

git commit -m "Add Site 3 infrastructure"
# Everything stays in sync: Terraform + Ansible + Docs
```

### Team Growth

If the team grows beyond 5 people:
- **Keep mono-repo**: Add CODEOWNERS for review responsibilities
- **Branch strategy**: Feature branches per component
- **CI optimization**: Parallel jobs for faster feedback

### Multi-Site at Scale (10+ sites)

At 10+ sites, consider:
- **Repo-per-site**: Each site becomes its own repo
- **Central mono-repo**: Core services (NetBox, Elastic) remain mono-repo
- **Template repo**: Reusable site templates

**But for this project**: 2-3 sites = mono-repo is optimal

---

## Conclusion

The **mono-repository strategy** is the optimal choice for T-NSA-810-CIA because:

1. **Tight Coupling**: Infrastructure, docs, and automation are interdependent
2. **Small Team**: 5 collaborators with uniform access needs
3. **GitOps Principles**: Single source of truth, atomic commits
4. **Simplified Workflow**: One repo, one pipeline, one version
5. **Disaster Recovery**: Complete infrastructure state in one clone
6. **Academic Context**: Fixed scope, short timeline, learning focus

The structure provides a **scalable foundation** while avoiding the **unnecessary complexity** of multi-repo coordination for a project of this size.

---

## References

- [GitOps Principles](https://www.gitops.tech/)
- [Monorepo vs Multi-repo](https://www.atlassian.com/git/tutorials/monorepos)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Infrastructure as Code Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices/index.html)