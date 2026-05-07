## Emergency VPN Cut-Off & Recovery Procedure

Use this procedure when an immediate VPN cut-off is required (security incident, misconfiguration, suspicious activity).

> ⚠️ If the VPN is cut, the Bastion (S2-JS) is **not** reachable via SSH. Recovery is done via Proxmox console (out-of-band access). See [Out-of-Band Recovery](#out-of-band-recovery).

---

## Emergency Cut-Off

### Option A — Stop the VPN tunnel only (recommended)

**On pfSense Site 2 → Status → OpenVPN**

1. Locate the `S2S Site1-Site2 UDP4:1195` server instance
2. Click the **⏹️ stop** icon
3. Tunnel is immediately cut — Site 1 can no longer reach Site 2 VLANs

> This is the safest option. pfSense remains fully accessible via Proxmox console.

### Option B — Block VPN at firewall level

**On pfSense Site 2 → Firewall → Rules → WAN**

1. Locate the rule `S2S VPN Site1-Site2` (port 1195 UDP) under the `⚠️ EMERGENCY RULES` separator
2. Click the **disable** toggle
3. Click **Apply Changes**

> Use this option if you suspect the VPN endpoint itself is compromised.

### Option C — Block SSH at firewall level

**On pfSense Site 1 or Site 2 → Firewall → Rules → WAN**

1. Locate the rule `[EMERGENCY] Kill Switch - Block SSH` under the `⚠️ EMERGENCY RULES` separator
2. Click the **enable** toggle
3. Click **Apply Changes**

> Use this option if you suspect an SSH-based intrusion. Can be activated independently of the VPN cut-off.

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

### If blocked via Option C

**Firewall → Rules → WAN**

1. Locate the rule `[EMERGENCY] Kill Switch - Block SSH`
2. Click the **disable** toggle to deactivate the block
3. Click **Apply Changes**

---

## Out-of-Band Recovery

If VPN and/or SSH access is cut, the team retains access via **Proxmox console (noVNC)** on both sites, independent of VPN and firewall state.

1. Log in to Proxmox
2. Open the pfSense VM console (noVNC)
3. Access the pfSense web UI or shell directly
4. Re-enable the relevant rules or restart OpenVPN as needed

> The Bastion (S2-JS, `192.168.10.10`) is only reachable via VPN. It is **not** exposed directly on the internet.

---

## Observed Recovery Times

| Scenario | Detection time | Recovery time |
|---|---|---|
| Client stopped on Site 1 | ~35 seconds on Site 2 | < 35s after client restart |
| Server stopped on Site 2 | Immediate on Site 1 | < 35s after server restart |
| SSH blocked (Option C) | Immediate | < 1 min after rule disabled |