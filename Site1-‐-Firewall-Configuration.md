# Relevant Ticket
Ticket 57: Foundational Network Configuration (S1-FW)
What's this ticket is about
1. VLAN configuration
   Inside pfSense's web UI, create virtual interfaces tagged with VLAN IDs (10 for servers, 20 for database) on top of the physical network card. This is foundational, everything else depends on this being done first.
2. DHCP configuration
   Mapping static IPs
3. Firewall rules
   VLAN 10 <-> VLAN 20
4. DNS forwarding
   Configuring pfSense so that machines on Site 1 can resolve names like `site2.bastion.internal` by forwarding those queries through the VPN tunnel to Site 2's pfSense
5. VPN
   Configuring Site 1's pfSense to connect to Site 2's OpenVPN server as a client

✅ Completed
- VLAN Configuration: Created VLAN 10 (SERVERS, 10.0.10.0/24) and VLAN 20 (DATABASE, 10.0.20.0/24) on parent interface vtnet0.
- DHCP Configuration: DHCP server enabled on both VLAN interfaces
- DNS Resolver: DNS Resolver enabled on All interfaces

🔴 Blocked
- VPN Setup: blocked on ticket #47 (OpenVPN server deployment on Site 2) which is not yet complete. Cannot configure Site 1 as a VPN client until the server side is ready.
- DNS forwarding verification across sites: blocked on the same dependency. Domain override is pre-configured and ready, but cannot be tested until the VPN tunnel is established.

# Steps
## VLAN configuration

1. Create the VLANs

- Log in pfSense GUI
- Go to `Interfaces -> Assignments -> VLANs -> Add`
  For VLAN 10:
  Parent interface: your LAN physical interface (e.g. vtnet1)
  VLAN tag: 10
  Description: SERVERS

  For VLAN 20:
  Parent interface: same LAN physical interface
  VLAN tag: 20
  Description: DATABASE

2. Assign the VLANs

- Go to `Interfaces → Assignments`
- add each VLAN as a new interface, then go into each one and set:
  Enable the interface ✓
  IPv4: Static
  IP address: 10.0.10.254/24 for VLAN 10, 10.0.20.254/24 for VLAN 20

## DHCP configuration

1. DHCP Server for VLAN 10 (Servers)
   Go to `Services → DHCP Server` and click the `LAN` tab.
   Set the following:

   Generale Settings -> Enable: ✓ checked Enable DHCP server on LAN interface
   Primary Address Pool -> Address Pool Range:
   Range from: 10.0.10.10
   Range to: 10.0.10.50

   Server Options -> DNS Servers
   DNS Server 1: 10.0.10.254 (pfSense itself)

   Other DHCP Options -> Gateway
   Gateway: 10.0.10.254
   
   Then scroll down and click Save -> Apply.

2. DHCP Server for VLAN 20 (Database)
   Still in `Services → DHCP Server`, click the `OPT1` tab.
   Set the following:

   Generale Settings -> Enable: ✓ checked Enable DHCP server on OPT1 interface.
   Primary Address Pool -> Address Pool Range:
   Range from: 10.0.20.10
   Range to: 10.0.20.50

   Server Options -> DNS Servers
   DNS Server 1: 10.0.20.254

   Other DHCP Options -> Gateway
   Gateway: 10.0.20.254

   Then scroll down and click Save -> Apply.

## Firewall rules
Go to `Firewall -> Rules`

1. Select the VLAN 10 interface tab
   Add following on the LAN tab

- Rule 1:
  Action: `Pass`
  Source: `10.0.10.0/24`
  Protocol: `TCP`
  Source: in dropdown list choose Network, then `10.0.10.0/24`
  Destination: in dropdown choose Network then`10.0.20.1/32` (your DB server's IP), in Destination Port Range section keep other in the dropdown list, and then in `From` type `5432`, `To` type 5432
  Description: `Allow App to DB PostgreSQL`
- Rule 2:
  Action: `pass`
  Interface: `LAN`
  Protocol: `TCP/UDP`
  Source: `10.0.10.0/24
  Destination: `This firewall (self)` from `DNS(53)` to `DNS(53)` Description:`Allow DNS queries to pfSense`
- Rule 3:
  Action: `Block`
  Interface: `LAN`
  Protocol: `Any`
  Source: `10.0.10.0/24`
  Destination: `10.0.20.0/24`
  Description: `Deny all other traffic VLAN10 to VLAN20`

Click **Save** after each rule, then click **Apply Changes** once all three are added.

2. Select the VLAN 20 interface tab
   Add following on the OPT1 tab

- Rule 1
  Action: `Pass`
  Interface: `OPT1`
  Protocol: `TCP`
  Source: `10.0.20.0/24`
  Destination: `10.0.10.0/24`, port `5432`
  Description: `Allow DB responses to App`
- Rule 2
  Action: `Block`
  Interface: `OPT1`
  Protocol: `Any`
  Source: `10.0.20.0/24`
  Destination: `10.0.10.0/24`
  Description: `Deny all other traffic VLAN20 to VLAN10`

Click **Save**, then **Apply Changes**.

## DNS Forwarding

1. DNS set up

- Go to `Services → DNS Resolver`
  Make sure it's enabled, then check these options:

  Enable DNS Resolver: ✓
  Network Interfaces: select `all`
  Outgoing Network Interfaces: `WAN`
  DNSSEC: ✓
  Register DHCP leases: ✓
  Register DHCP static mappings: ✓

Click **Save**.

- Add Host Overrides for Site 1's own machines. Go to `Services → DNS Resolver → Host Overrides` and add:
  | Host | Domain | IP | Description |
  | -------- | -------------- | ----------- | --------------- |
  | app | site1.internal | 10.0.10.1 | App Server |
  | db | site1.internal | 10.0.20.1 | Database Server |
  | firewall | site1.internal | 10.0.10.254 | pfSense S1-FW |

2. Add Domain Override for Site 2 (pre-configure for when VPN is ready)
   Go to `Services → DNS Resolver → Domain Overrides` and add:

   | Domain         | IP         | Description                                    |
   | -------------- | ---------- | ---------------------------------------------- |
   | site2.internal | 172.16.0.1 | Forward Site 2 queries to S2-FW via VPN tunnel |

Click **Save** and **Apply Changes**.

# Comme Trouble Shooting

## Timeout error to access the pfsense login page

Description:
Cannot access pf GUI through http://5.196.51.50/, get "took too long to respond" error in browser.

Reason (given by AI of course I know nothing):
pfSense blocks WebGUI access on the WAN interface by default, and since I have restarted/modified things, that rule may have been reset. PfSense has a built-in anti-lockout rule that normally protects you on the LAN side. But your setup only has a WAN interface (vnet0), so you were previously accessing the WebGUI directly over WAN — which pfSense considers a security risk and may block after changes.

Solution (given by AI of course I know nothing):
In the pfSense menu, type 8 to open a shell, then run this command `pfSsh.php playback enableallowallwan` to re-enables WebGUI access on the WAN interface.
And also make sure in WebGUI, go to System → Advanced → Admin Access that "WebGUI redirect" and "Anti-lockout rule" are enabled. This prevents this from happening again after restarts.

## WAN and LAN on seperate physical interfaces

This is something Claude asked me to flag a constrain but I do I understand what Claude actually meant? Of course no.
Notice that vnet0 (your WAN) and vtnet0 (your VLAN parent) look like they might be the same physical interface with different naming. In a real segmented setup you'd want WAN and LAN on separate physical interfaces.

## Justification for the firewall rules
VLAN 10 (App Server side)
Rule 1 — Allow App to DB on port 5432: The application server needs to read and write data to the PostgreSQL database. Port 5432 is the standard PostgreSQL port. Only this specific port is allowed, meaning the app server cannot interact with the database in any other way.
Rule 2 — Allow DNS to pfSense on port 53: The app server needs to resolve internal hostnames (like db.site1.internal). DNS traffic is allowed only to pfSense itself, not to any external or arbitrary destination.
Rule 3 — Block all other VLAN 10 to VLAN 20 traffic: Any traffic from the app server to the database network that doesn't match the rules above is explicitly denied. This enforces least privilege — the app server can only do what it strictly needs to, nothing more.

VLAN 20 (Database side)
Rule 1 — Allow DB responses to App on port 5432: The database needs to be able to send responses back to the app server. Without this return traffic rule, queries would be sent but answers would never arrive.
Rule 2 — Block all other VLAN 20 to VLAN 10 traffic: The database has no legitimate reason to initiate connections toward the app server. Blocking this prevents a compromised database from being used to attack other parts of the network.

## Notes for the defense
- VLAN segmentation is enforced at pfSense level since Proxmox bridges are not VLAN-aware in this environment — this is a known infrastructure constraint, not a design flaw
- Firewall rules between VLAN 10 and VLAN 20 directly address evaluator feedback on inter-VLAN traffic control
- Default-deny baseline is applied on both VLAN interfaces
