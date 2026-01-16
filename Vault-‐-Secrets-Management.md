## Deployment Model

HashiCorp Vault will be deployed as a **self-hosted service** inside the infrastructure, running on a **dedicated service VM**.

This VM will be located on the **remote/cloud Proxmox site (Site 2)**, which already hosts shared and centralized services such as:
- Observability (Elasticsearch)
- IPAM (NetBox)

Placing Vault on the remote site allows:
- Centralized secret management for all sites
- Reduced exposure of sensitive services on the on-prem site
- Easier scalability when adding new sites in the future

Vault is **not consumed as an external SaaS**; it is fully controlled and operated within the infrastructure.

## Network Exposure and Access Model

Vault exposes an **HTTPS API** that is consumed by authorized services and administrators.

Network access to Vault is strictly controlled:

- Vault listens only on a **private service network**
- Access is allowed exclusively from:
  - Bastion host (administrative access)
  - Authorized service VMs (NetBox, applications, automation tools)
- No direct internet exposure

All communications with Vault are:
- Encrypted using TLS
- Logged through Vault audit mechanisms

## Authentication and Authorization

Vault authentication follows a **machine-oriented model**:

- Human administrators authenticate via:
  - Temporary tokens (issued through the bastion host)
- Services authenticate using:
  - AppRole (role_id + secret_id)
  - Short-lived credentials

Authorization is enforced via **Vault policies**, defining:
- Which secrets a client can access
- Read/write permissions
- Token lifetimes (TTL)

### Summary:

Vault separates authentication (who you are) from authorization (what you can do).

Human administrators access Vault through the bastion host and use temporary tokens.
Services authenticate using AppRole, which provides a dedicated machine identity with limited privileges.

Access rights are defined by Vault policies, specifying which secrets can be accessed, the allowed actions, and token lifetimes.

This model ensures that each user or service only has the minimum permissions required, following the principle of least privilege.

This approach enforces **least privilege by design**.

## Integration with Other Components

Vault integrates with the rest of the infrastructure as follows:

- **VPN**
  - Storage of private keys and certificates
- **NetBox**
  - Secure storage of API tokens
- **Applications**
  - Runtime retrieval of secrets via API
- **Automation / IaC**
  - Secrets injected at execution time, never stored in repositories

No secrets are committed to Git repositories or embedded in configuration files.

## Security Considerations

- Vault data is encrypted
- Unsealing and key management are handled explicitly
- Access is fully auditable
- Secrets can be revoked or rotated without redeploying services

Vault therefore becomes a **central security control point** of the infrastructure.

## Summary

- Vault runs as a **dedicated service VM**
- Hosted on the **remote/cloud Proxmox site**
- Accessed via a **secured internal API**
- No public exposure
- Strong authentication and authorization model
- Centralized and scalable secret management
- The bastion host acts as a controlled access point to Vault, but all authentication and token issuance are handled by Vault itself.

## Resources & References

### Official Documentation

- [HashiCorp Vault – Official Documentation](https://developer.hashicorp.com/vault/docs)  
  Comprehensive reference for Vault concepts, architecture, and usage.

- [Vault Installation Guide](https://developer.hashicorp.com/vault/docs/install)  
  Step-by-step instructions to install Vault on Linux systems.

- [Vault Architecture Overview](https://developer.hashicorp.com/vault/docs/internals/architecture)  
  Detailed explanation of Vault internal components and workflows.

### Authentication & Authorization

- [Vault Authentication Methods](https://developer.hashicorp.com/vault/docs/auth)  
  Overview of all supported authentication backends (Token, AppRole, LDAP, etc.).

- [AppRole Authentication Method](https://developer.hashicorp.com/vault/docs/auth/approle)  
  Machine-oriented authentication model used for services and automation.

- [Vault Policies](https://developer.hashicorp.com/vault/docs/concepts/policies)  
  How to define fine-grained access control using policies.

### Security Model

- [Vault Security Model](https://developer.hashicorp.com/vault/docs/internals/security)  
  Explanation of encryption, threat model, and trust boundaries.

- [Vault Audit Devices](https://developer.hashicorp.com/vault/docs/audit)  
  How Vault logs access and operations for traceability and compliance.

### Integration & Operations

- [Vault API Documentation](https://developer.hashicorp.com/vault/api-docs)  
  REST API reference used by applications and automation tools.

- [Vault CLI Documentation](https://developer.hashicorp.com/vault/docs/commands)  
  Command-line interface reference for administration and operations.

- [Vault Production Hardening](https://developer.hashicorp.com/vault/tutorials/operations/production-hardening)  
  Best practices for running Vault securely in production environments.

### Related Infrastructure Components

- [Zero Trust Architecture (NIST SP 800-207)](https://csrc.nist.gov/publications/detail/sp/800-207/final)  
  Reference model aligned with Vault’s access philosophy.
