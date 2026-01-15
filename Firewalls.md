# Firewalls

---

## Context

Hybrid infrastructure with on-premise data center and cloud environment.

---

## Firewall Technology Choice

### Selected Solution

- **pfSense** for perimeter firewall  
  [[Documentation](https://docs.netgate.com/pfsense/en/latest/)]
- **nftables** for host firewall (VMs)  
  [[Documentation](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page)]

---

### Why pfSense

- Recommended by the subject
- Dedicated firewall OS
- Centralized management
- VPN / NAT / VLAN support

---

### Why nftables

- Linux standard
- Lightweight
- Host-level security
- Wide adoption

---

### Alternatives Considered

#### iptables

- Deprecated
- Replaced by nftables

#### nftables as perimeter firewall

- Possible but complex
- Lower readability
- Higher operational cost

#### UFW

- Simpler but less flexible
- Not suitable for complex rulesets

---

### Final Decision

Combination of pfSense and nftables to separate responsibilities.

---

## Firewall Architecture Overview

This project uses a dual firewall strategy:

- **pfSense** as perimeter firewall
- **nftables** for host-level hardening (VMs)

This combination allows for a clear separation of responsibilities, with pfSense handling network-wide traffic management and nftables providing granular control at the host level.

---

### Perimeter Firewall: pfSense

pfSense is deployed at the network edge to manage incoming and outgoing traffic. It provides robust features such as VPN support, NAT, and VLAN management, making it suitable for complex network environments.

---

### Host Firewall: nftables

nftables is utilized on individual virtual machines to enforce host-level security policies. It offers a lightweight and flexible solution for managing firewall rules directly on the hosts, complementing the perimeter defenses provided by pfSense.

---

## Installation

- pfSense installation documentation
- nftables installation documentation

---

## Configuration

- pfSense configuration documentation
- nftables configuration documentation

---

## References

- https://docs.netgate.com/pfsense/en/latest/
- https://wiki.nftables.org/wiki-nftables/index.php/Main_Page
