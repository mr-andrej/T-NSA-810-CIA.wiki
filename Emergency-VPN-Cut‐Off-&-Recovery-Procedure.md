> Use this procedure when an immediate VPN cut-off is required (security incident, misconfiguration, suspicious activity).  
> The Bastion server (S2-JS) remains reachable via SSH even when the VPN is down.
 
---
 
## Emergency Cut-Off
 
### Option A — Stop the VPN tunnel only (recommended)
 
**On pfSense Site 2 → Status → OpenVPN**
 
1. Locate the `S2S Site1-Site2 UDP4:1195` server instance
2. Click the **⏹️ stop** icon
3. Tunnel is immediately cut — Site 1 can no longer reach Site 2 VLANs
> This is the safest option. pfSense remains fully accessible and the Bastion is unaffected.
 
### Option B — Block VPN at firewall level
 
**On pfSense Site 2 → Firewall → Rules → WAN**
 
1. Locate the rule `S2S VPN Site1-Site2` (port 1195 UDP)
2. Click the **disable** toggle
3. Click **Apply Changes**
> Use this option if you suspect the VPN endpoint itself is compromised.
 
---
 
## Recovery
 
### If stopped via Option A
 
**Status → OpenVPN** → click **▶️ restart** on the S2S server instance.
 
Site 1 client will automatically reconnect within ~35 seconds — no action required on Site 1.
 
### If blocked via Option B
 
**Firewall → Rules → WAN**
 
1. Re-enable the rule `S2S VPN Site1-Site2`
2. Click **Apply Changes**
3. **Status → OpenVPN** → restart the S2S server instance if needed
---
 
## Emergency Access (Bastion)
 
If both VPN and firewall rules are cut, administrative access is still possible via the Bastion:
 
```
ssh <user>@<bastion-public-ip> -p 22
```
 
The Bastion (S2-JS, `192.168.10.10`) is always reachable directly from the internet on port 22, independent of the VPN state.
 
---
 
## Observed Recovery Times
 
| Scenario | Detection time | Recovery time |
|---|---|---|
| Client stopped on Site 1 | ~35 seconds on Site 2 | < 35s after client restart |
| Server stopped on Site 2 | Immediate on Site 1 | < 35s after server restart |
 
---
 
## Related Runbooks
 
- [Site-to-Site VPN Setup — Site 2 Server](./s2s-vpn-runbook.md)
- [Site-to-Site VPN Setup — Site 1 Client](./s2s-vpn-site1-runbook.md)