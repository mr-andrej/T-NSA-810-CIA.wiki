> Goal: Configure Site 2 (S2-FW) as the OpenVPN server for the site-to-site tunnel with Site 1.  
> The tunnel runs on port **1195** (separate from the admin VPN on 1194).
 
---
 
## Network Reference
 
| | Site 1 | Site 2 |
|---|---|---|
| SERVERS VLAN | `10.0.10.0/24` | — |
| DATABASE VLAN | `10.0.20.0/24` | — |
| DMZ VLAN | — | `192.168.10.0/24` |
| MONITORING VLAN | — | `192.168.20.0/24` |
| Tunnel network | `172.16.0.2` | `172.16.0.1` |
| WAN (public IP) | — | `5.196.45.7` |
 
---
 
## 1. Create Certificates
 
### Server certificate (Site 2)
 
**System → Cert. Manager → Certificates → Add**
 
| Field | Value |
|---|---|
| Method | Create an internal Certificate |
| Descriptive name | `s2s-site2-server` |
| Certificate Authority | `site2-vpn-ca` |
| Key type | RSA, 2048 |
| Digest Algorithm | SHA256 |
| Lifetime | 398 |
| Common Name | `s2s-site2-server` |
| Certificate Type | **Server Certificate** |
 
### Client certificate (for Site 1)
 
**System → Cert. Manager → Certificates → Add**
 
| Field | Value |
|---|---|
| Method | Create an internal Certificate |
| Descriptive name | `s2s-site1-client` |
| Certificate Authority | `site2-vpn-ca` |
| Key type | RSA, 2048 |
| Digest Algorithm | SHA256 |
| Lifetime | 398 |
| Common Name | `s2s-site1-client` |
| Certificate Type | **User Certificate** |
 
---
 
## 2. Create the OpenVPN Server
 
**VPN → OpenVPN → Servers → Add**
 
| Field | Value |
|---|---|
| Server mode | **Peer to Peer (SSL/TLS)** |
| Protocol | UDP on IPv4 only |
| Interface | WAN |
| Local port | **1195** |
| Description | `S2S Site1-Site2` |
| TLS Configuration | ✅ Use a TLS Key (auto-generate) |
| Peer Certificate Authority | `site2-vpn-ca` |
| Server certificate | `s2s-site2-server` |
| DH Parameter Length | 2048 bit |
| Auth digest algorithm | SHA256 |
| IPv4 Tunnel Network | `172.16.0.0/30` |
| IPv4 Local networks | `192.168.10.0/24, 192.168.20.0/24` |
| IPv4 Remote networks | `10.0.10.0/24, 10.0.20.0/24` |
 
---
 
## 3. Firewall Rules
 
### Open port 1195 on WAN
 
**Firewall → Rules → WAN → Add**
 
| Field | Value |
|---|---|
| Action | Pass |
| Protocol | UDP |
| Source | any |
| Destination | WAN address |
| Destination port | 1195 |
| Description | `S2S VPN Site1-Site2` |
 
### Allow tunnel traffic on OpenVPN interface
 
**Firewall → Rules → OpenVPN → Add**
 
| Field | Value |
|---|---|
| Action | Pass |
| Protocol | any |
| Source | any |
| Destination | any |
| Description | `Allow Site1 traffic` |
 
→ **Save** → **Apply Changes** after each rule.
 
---
 
## 4. Export Client Configuration for Site 1
 
The Client Export Utility does not support Peer-to-Peer servers. Export manually:
 
1. **System → Cert. Manager → CAs** → export `site2-vpn-ca` certificate
2. **System → Cert. Manager → Certificates** → export `s2s-site1-client` certificate and private key
3. **VPN → OpenVPN → Servers → Edit** (port 1195) → copy the auto-generated TLS Key
Assemble the `.ovpn` file with the following structure:
 
```
client
dev tun
proto udp4
remote 5.196.45.7 1195
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
connect-retry 5
connect-retry-max infinite
verb 3
 
<ca>
... site2-vpn-ca certificate ...
</ca>
 
<cert>
... s2s-site1-client certificate ...
</cert>
 
<key>
... s2s-site1-client private key ...
</key>
 
<tls-auth>
... TLS static key ...
</tls-auth>
key-direction 1
```
 
---
 
## 5. Hand Off to Site 1
 
Transmit the `.ovpn` file to the Site 1 administrator.
 
On Site 1 pfSense, they must configure an OpenVPN **client** pointing to `5.196.45.7:1195` using the provided file, and add the following firewall rules:
- Allow outbound traffic to `192.168.10.0/24` and `192.168.20.0/24` via the tunnel
- Allow inbound traffic from `192.168.100.0/24` (Site 2 VPN network)
---
 
## Acceptance Criteria
 
- [ ] Tunnel comes up automatically on pfSense restart
- [ ] Site 1 can ping Site 2 VLANs (`192.168.10.x`, `192.168.20.x`)
- [ ] Site 2 can ping Site 1 VLANs (`10.0.10.x`, `10.0.20.x`)
- [ ] No authentication errors in **Status → OpenVPN**
- [ ] Reconnection works after network interruption