## Deployment

### Core components to deploy

## Grafana

Grafana is a visualization and analytics platform used to display metrics and logs collected from multiple data sources.

In the context of our project, Grafana primarily supports:

- Unified observability interface
- Infrastructure monitoring dashboards
- Security visibility dashboards
- Operational performance visualization
- Centralized access for administrators

Grafana does not collect data itself.  
It connects to data sources in our project such as:

- Prometheus (metrics)
- Elasticsearch (logs)

---

## Role in Our Architecture

Grafana acts as a **single pane of glass** for observability.

Instead of accessing multiple tools:

- Prometheus for metrics
- Elasticsearch / Kibana for logs

Administrators can use Grafana as the main monitoring interface.

This reduces operational complexity and limits exposed services.

---

## Data Sources Configuration

### Prometheus (Metrics)

Grafana connects to Prometheus to visualize:

- CPU usage
- Memory usage
- Disk utilization
- Network traffic
- Container resource consumption
- Service latency
- Error rates

Prometheus remains responsible for:

- Metrics storage
- Time-series database
- Alert rule evaluation

---

### Elasticsearch (Logs)

Grafana connects to Elasticsearch to visualize:

- SSH access logs
- Firewall events
- VPN connections
- Application errors
- System logs
- Security-related events

Elasticsearch remains responsible for:

- Log indexing
- Search capability
- Data retention

---

## Alerting Capabilities

Grafana can define alerts based on:

- Prometheus metrics
- Elasticsearch queries

Example alerts:

- High CPU usage
- Service unavailable
- High error rate
- Suspicious login attempts

Notifications can be sent via:

- Email
- Slack
- Webhook
- Other supported integrations

---

## Security Considerations

Grafana should:

- Be accessible only via VPN or Admin network
- Not be publicly exposed
- Use HTTPS
- Require authentication

Recommended configuration:

- Local users or SSO authentication
- Role-based access control (RBAC)
- Read-only dashboards for non-admin users

Grafana should be placed in:

Admin / Monitoring network segment

---

## Deployment Type

Grafana can be deployed:

- As a Docker container
- As a system service
- In Kubernetes environments

In our project, we opt for:

Self-managed deployment, containerized inside the Monitoring VM.

A single instance is sufficient for the current scale of the infrastructure.

---

## Suggested Network Placement

| Component | Network Segment | Reason |
|-----------|----------------|--------|
| Grafana | Admin / Monitoring | Centralized observability |
| Prometheus | Admin / Monitoring | Metrics storage |
| Elasticsearch | Admin / Monitoring | Log storage |

---

## Firewall Rules Example

- Allow Admin → Grafana (HTTPS)
- Allow Grafana → Prometheus
- Allow Grafana → Elasticsearch
- Deny all external inbound access

Grafana does not require public exposure.

All access should be restricted to:

- VPN clients
- Admin network
- Bastion-based access if required

---

## Observability Positioning

Grafana provides:

- Centralized dashboards
- Cross-source visualization
- Reduced operational complexity

Prometheus handles metrics collection.  
Elasticsearch handles log storage and search.  
Grafana provides the visualization layer.

This architecture ensures:

- Clear separation of responsibilities
- Minimal attack surface
- Centralized monitoring access
- Scalable observability design
