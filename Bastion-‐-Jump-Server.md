## Context

The project defines a hybrid infrastructure composed of:
- an on-premise data center hosting the client applications and data (**Site 1**)
- a remote / cloud environment acting as a secure access and control zone (**Site 2**)

The subject explicitly mentions both environments and implies a separation of concerns between them.

In this context, a bastion host is introduced to securely manage administrative access to the infrastructure.

## Bastion Location: Remote / Cloud Environment

The bastion host is deployed in a **dedicated VM** on the remote / cloud site and is deployed on a minimal Linux-based operating system.

This choice is driven by two main reasons:

- It follows the architecture described in the subject
- It is the most logical and common design in enterprise environments

Placing the bastion in the cloud environment allows:
- a single, controlled entry point from the WAN
- no direct administrative access to the on-premise data center
- a clear separation between exposure (cloud) and production workloads (on-prem)

The on-premise data center remains fully isolated and is only reachable through private network links.

## Bastion Role and Purpose

The bastion host acts as a secure jump point for administrators.

Its responsibilities are limited to:
- providing a controlled SSH access point
- enforcing authentication and access control
- acting as an intermediary between administrators and internal systems

The bastion does not host business logic, applications, or data.

## Access Methods

Administrators can access the bastion using the following methods:

- SSH + VPN access from the WAN using authenticated user accounts
- VPN access, allowing administrators to join the internal management network

Once connected to the VPN, the bastion is accessed as an internal resource.

Details about VPN configuration and authentication are documented separately and are not covered in this page as it does not concern the Bastion VM directly.

## Bastion Environment Philosophy

The bastion host follows a strict minimalism principle.

It is designed to expose the smallest possible attack surface while still fulfilling its role.

## What Is Required on the Bastion

Only essential components are installed and enabled:

- SSH server
- User account management
- Basic system logging
- Network tools required for administration
- Security updates and minimal system services

The bastion exists solely to allow controlled access to internal systems.

## What Is Not Required on the Bastion

The following elements must not be present on the bastion:

- Application services
- Databases
- Development tools
- Web servers
- Package managers not strictly required
- Unused network services

The bastion is not a workstation and not a general-purpose server.

## Bastion Scope and Architecture Clarification

The bastion is a single virtual machine with a clearly defined role.

It is not the entirety of the remote / cloud site.

The remote / cloud environment may contain other virtual machines, such as:
- firewall or routing components
- VPN endpoints
- monitoring or control services

However, the bastion itself remains a dedicated VM whose sole purpose is administrative access.

Administrators connect directly to the bastion, then reach internal systems through private networks or VPN tunnels.

## Security Considerations

Key security principles applied to the bastion include:

- no direct access to on-premise systems from the WAN
- centralized administrative entry point
- strong authentication mechanisms
- minimal installed surface
- clear separation of responsibilities

This approach improves auditability, traceability, and overall infrastructure security.

## Summary

The bastion host is deployed in the remote / cloud environment as a dedicated and minimal administrative entry point.

It enables secure access to the on-premise data center while maintaining strong isolation and control, fully aligned with the subject requirements and enterprise best practices.

## Useful Links and References

- ...
