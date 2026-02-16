## Deployment

### Core components to deploy

## Prometheus

Prometheus is an open-source monitoring and alerting system designed for time-series metrics collection.

In the context of our project, Prometheus primarily supports:

- Infrastructure monitoring: CPU, memory, disk and network metrics  
- Service monitoring: Availability and performance of critical services  
- Operational awareness: Detecting overload, instability, or service degradation  
- Alerting foundation: Triggering alerts based on defined thresholds  

Prometheus collects metrics by scraping HTTP endpoints (`/metrics`) exposed by services and exporters.

---

## What Prometheus monitors in our project

### Infrastructure metrics (via Node Exporter)

- CPU usage  
- Memory usage  
- Swap usage  
- Disk utilization  
- Network throughput  
- Load average  
- Uptime  

This provides visibility into:

- VPS health  
- Bastion resource usage  
- Monitoring VM performance  
- Potential resource exhaustion  

---

### Container metrics (via cAdvisor)

- CPU per container  
- Memory per container  
- Container restarts  
- Resource limits vs actual usage  

---

### Service-level metrics

If custom metrics are exposed by internal services (e.g. NetBox, DNS, API):

- Request rate  
- Error rate  
- Response time (p95 / p99)  
- Service availability  
- Queue size  
- Dependency latency  

---

## Alerting Capabilities

Prometheus supports rule-based alerting.

Example alerts:

- CPU > 90% for 5 minutes  
- Disk usage > 80%  
- Service unavailable  
- High error rate on internal API  
- VPN service down  

Alertmanager (optional component) can:

- Send email notifications  
- Trigger Slack alerts  
- Call webhooks  
- Integrate with incident management tools  

---

## Security Considerations

Prometheus does not provide strong native authentication by default.

Security strategy in our project:

- Not publicly exposed  
- Placed inside the Admin / Monitoring network  
- Accessible only via VPN or Bastion  
- Reverse proxy with authentication if required  
- TLS encryption for internal traffic if needed  

---

## Deployment Type

Prometheus can be deployed:

- As a container (Docker)  
- As a system service  
- As part of Kubernetes  

In the context of this project, we opt for:

Self-managed deployment, containerized inside the Monitoring VM.

Since the infrastructure remains limited in scale, a single Prometheus instance is sufficient and does not require clustering or federation at this stage.

---

## Suggested Network Placement

| Component       | Network Segment       | Reason                               |
|---------------|----------------------|--------------------------------------|
| Prometheus    | Admin / Monitoring   | Sensitive operational metrics        |
| Node Exporter | Each monitored host  | Local metric exposure                |
| cAdvisor      | Container hosts      | Container-level monitoring           |
| Alertmanager  | Admin network        | Controlled alert distribution        |

---

## Firewall Rules Example

- Allow Prometheus → Node Exporter (TCP 9100)  
- Allow Prometheus → cAdvisor (TCP 8080)  
- Allow Prometheus → internal services `/metrics`  
- Deny all external inbound access  

Prometheus operates in pull mode, meaning:

- It initiates metric collection  
- Exporters do not push data  
- No inbound exposure required on Prometheus itself (except admin access)  

**Prometheus operates in pull mode. It periodically scrapes metrics endpoints exposed by monitored hosts. Only internal network access from the Monitoring VM to target hosts is required. No public exposure is necessary.**

---

## Integration with Bastion Host

The bastion host is also a monitored component.

Collected metrics:

- CPU usage  
- SSH daemon health  
- Network traffic  
- System load  

Flow example:

Admin → VPN → Bastion → Internal Services  
Prometheus → Bastion (metrics scrape)

This ensures that:

- The security gateway itself is continuously monitored  
- Resource exhaustion or anomalies are detected early  

---

## Observability Positioning

Prometheus complements Elasticsearch.

- Elasticsearch handles logs and security events  
- Prometheus handles metrics and performance monitoring  

Together, they provide:

- Security visibility  
- Operational visibility  
- Infrastructure stability monitoring  

Prometheus data will be visualized through Grafana in order to centralize observability within a unified dashboard interface.
