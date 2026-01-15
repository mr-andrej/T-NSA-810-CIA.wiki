# Context

Hybrid infrastructure with on-premise data center and cloud environment.

# Firewall Architecture Overview

This project uses a dual firewall strategy:

- **pfSense** as perimeter firewall
- **nftables** for host-level hardening (VMs)

This combination allows for a clear separation of responsibilities, with pfSense handling network-wide traffic management and nftables providing granular control at the host level.


### Perimeter Firewall: pfSense

pfSense is deployed at the network edge to manage incoming and outgoing traffic. It provides robust features such as VPN support, NAT, and VLAN management, making it suitable for complex network environments.


### Host Firewall (VMs): nftables

nftables is utilized on individual virtual machines to enforce host-level security policies. It offers a lightweight and flexible solution for managing firewall rules directly on the hosts, complementing the perimeter defenses provided by pfSense.


# Firewall Technology Choice

#### Selected Solution

- **pfSense** for perimeter firewall  
- **nftables** for host firewall (VMs)  

#### Why are we using pfSense?

- It's a powerful open-source firewall and routing platform based on FreeBSD. Developed and actively maintained by Netgate.
- Dedicated firewall OS
- Allows for centralised management
- VPN / NAT / VLAN support


#### Why are we using nftables?

- Provides a simpler, more efficient alternative to iptables
- Linux standard
- Lightweight with unified IPv4/IPv6 handling
- Host-level security with rule tracing and multi-action rules
- Wide adoption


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

### Final Decision

A combination of **pfSense** and **nftables** will be used to separate responsibilities.

# Installation

- Sites: [pfSense installation documentation](https://docs.netgate.com/pfsense/en/latest/install/install-pfsense.html)
- VMs: [nftables installation documentation](https://docs.vultr.com/how-to-install-and-use-nftables-in-linux)

# Configuration

- [pfSense configuration documentation](https://docs.netgate.com/pfsense/en/latest/config/index.html)
- [nftables configuration documentation](https://docs.vultr.com/how-to-install-and-use-nftables-in-linux#configure-basic-nftables-firewall-rules)

# References & Links

- https://docs.netgate.com/pfsense/en/latest/
- https://wiki.nftables.org/wiki-nftables/index.php/Main_Page
- https://git.netfilter.org/nftables/ : tracking of the published version
- https://wiki.archlinux.org/title/Category:Firewalls