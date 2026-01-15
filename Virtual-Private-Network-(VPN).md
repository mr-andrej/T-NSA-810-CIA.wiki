## Context

The infrastructure is designed as a hybrid environment composed of:
- an on-premise data center (Site 1)
- a remote / cloud environment (Site 2)

A Virtual Private Network (VPN) is required to securely interconnect these environments and to provide controlled administrative access without exposing internal systems directly to the WAN.

## VPN Technology Choice

The project uses **OpenVPN** as the VPN solution.

OpenVPN is a widely adopted and mature VPN technology, suitable for both remote access and site-to-site topologies. It provides strong security guarantees while remaining flexible and well documented.

## Site-to-Site Topology (Site 1 ↔ Site 2)

A permanent site-to-site VPN tunnel is established between:

- Site 1: On-premise data center
- Site 2: Remote / cloud environment

This tunnel is always active and does not depend on individual user sessions.

Its purpose is to:
- interconnect internal networks securely
- allow controlled routing between sites
- avoid exposing on-premise systems directly to the Internet

The site-to-site VPN is handled at the network gateway level.

## Network Routing Between Sites

Once the site-to-site VPN is established:

- internal subnets from Site 1 are reachable from Site 2
- internal subnets from Site 2 are reachable from Site 1
- routing rules are explicitly defined and restricted

Only required networks and services are routed through the VPN tunnel.

Routing decisions are enforced by firewall rules to limit access paths and reduce the attack surface.

## Remote Access VPN (Administrative Access)

In addition to the site-to-site VPN, a remote access VPN is provided for administrators.

This VPN endpoint is hosted on Site 2 and acts as the single entry point for administrative access.

The access flow is as follows:

- administrators connect to the VPN over the Internet
- authentication is validated before network access is granted
- an internal IP address is assigned only after successful authentication
- access is restricted to authorized internal resources

## Authentication Model

Authentication is enforced at the VPN level.

Only authenticated users are allowed to join the internal network of Site 2.

The authentication process ensures that:
- unauthenticated users never reach internal networks
- access is centralized and auditable
- network access is granted before any system-level access

Once authenticated, users interact with internal systems using standard protocols such as SSH.

## Security Aspects

The VPN implementation provides several security guarantees:

- encrypted tunnels to protect data in transit
- mutual authentication between VPN endpoints
- isolation of internal networks from the WAN
- controlled exposure of services
- prevention of direct access to on-premise systems

The VPN acts as the primary network security boundary for administrative access.

## Separation Between VPN and Bastion Roles

It is important to clearly distinguish the role of the VPN from the role of the bastion host.

The VPN:
- provides secure network access
- authenticates users at the network level
- grants or denies access to internal networks

The bastion:
- does not authenticate VPN users
- does not manage VPN tunnels
- does not verify VPN status
- acts only as an administrative jump point

Once the VPN connection is established, the bastion is accessed as an internal resource using SSH. No additional VPN authentication is performed at the bastion level.

This separation avoids redundant security layers and keeps responsibilities clearly defined.

## Installation
- [Installation documentation](https://openvpn.net/as-docs/installation.html)

## Configuration
- [Configuration documentation](https://openvpn.net/community-docs/how-to.html)
- [Site-to-Site configuration documentation](https://openvpn.net/as-docs/tutorials/tutorial--site-to-site-network.html)
- [Authentication documentation - See the local section](https://openvpn.net/as-docs/authenticating.html#authenticating-users-for-access-server---openvpn)

## Summary

OpenVPN is used to implement both site-to-site and remote access VPNs.

The site-to-site VPN ensures secure and permanent connectivity between Site 1 and Site 2, while the remote access VPN provides controlled administrative access.

By separating VPN responsibilities from the bastion role, the architecture remains secure, readable, and aligned with enterprise best practices.

## Useful Links and References

- https://openvpn.net/
- https://openvpn.net/community-resources/
- https://en.wikipedia.org/wiki/OpenVPN
