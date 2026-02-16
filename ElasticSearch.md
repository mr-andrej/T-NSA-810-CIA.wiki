# Deployment
## Core components to deploy
### Elasticsearch
Elasticsearch is the distributed search and analytics engine, scalable data store, and vector database at the heart of all Elastic solutions. In the context of our project, Elasticsearch primarily supports:

- **Visibility**: Knowing what is happening across S1 and S2
- **Security monitoring**: Detecting abnormal access or traffic patterns
- **Auditability**: Retaining logs for bastion access, VPN usage, and admin actions

Elasticsearch itself logs:
- Authentication attempts
- Configuration changes
- API access
These logs can be:
- Indexed into Elasticsearch itself
- Used to demonstrate **security monitoring**

Elasticsearch includes built-in security:
- Users and roles
- Role-based access control (RBAC)
**Example roles:**
- `elastic_admin`: full access
- `viewer`: read-only dashboards
- `agent_writer`: index-only permissions

### Kibana 
Kibana is an user interface tool for Elasticsearch solution.
In the context of our project, it should be:
- Used by **administrators only**
- Accessed via HTTPS
- Often placed on the **Admin network**, or Behind a **firewall + bastion host**

**Security considerations:**
- Authentication via Elastic security (users/roles)
- TLS encryption between Kibana and Elasticsearch
- Restricted inbound access (admin IPs only)

### Usage strategy:
Although Kibana is the native interface for Elasticsearch, it will not be actively deployed or exposed in the initial version of the project. Elasticsearch data will instead be visualized through Grafana in order to maintain a unified observability interface. Kibana may be introduced later if advanced log forensics, complex Elastic queries, or dedicated security analytics capabilities become necessary.

## Deployment type
For Elasticsearch and Kibana, user can install either via cloud, or self-configure. Given the context of this project, we opt for the self-managed deployment option. Also considering that we will not have multiple elasticsearch instances running so we won't need an orchestrator. And here is the official [documentation](https://www.elastic.co/docs/deploy-manage/deploy/self-managed) about how to deploy Elasticsearch and Kibana.
### Suggested network placement
| Component       | Network Segment     | Reason |
|----------------|---------------------|--------|
| Elasticsearch  | Admin / Monitoring  | Sensitive data, restricted access |
| Kibana         | Admin (or via bastion) | Admin-only visibility |
| Elastic Agent  | All relevant hosts  | Local log collection |

**Firewall rules example:**
- Allow Admin → Kibana (TCP 5601)
- Allow Kibana → Elasticsearch (TCP 9200)
- Allow Agents → Elasticsearch (TCP 9200)
- Deny all other access

# Log Shippers
Such as Beats or Elastic Agent.
In the context of our project, it is nstalled on:
- Bastion host
- Firewalls (if supported)
- VPN gateway
- Critical servers (NetBox, DNS)

**Network flows:**
- Agents → Elasticsearch (TCP 9200, HTTPS)
- One-way, outbound only

# Integration with Bastion Host
The bastion host is a **critical log source**.

**Collected logs:**
- SSH access (success/failure)
- Command execution (if enabled)
- Session duration

**Flow example:**
```text
Admin → VPN → Bastion → Internal Services
Bastion → Elasticsearch (logs)
```

# other observability
The intervenant also mentioned [this](https://grafana.com/) observability tool.