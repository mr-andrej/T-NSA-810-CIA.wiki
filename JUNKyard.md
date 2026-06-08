<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JUNKyard - Centralized Log Aggregation</h1>
<p>JUNKyard is a lightweight, Go-based log aggregation system that replaces Elasticsearch for centralized log collection across S1 and S2. It provides a web UI, REST API, and full-text search across logs from all infrastructure VMs.</p>
<p>In the context of this project, JUNKyard primarily supports:</p>
<ul>
<li><strong>Visibility</strong>: Knowing what is happening across S1 and S2</li>
<li><strong>Security monitoring</strong>: Detecting abnormal access or traffic patterns</li>
<li><strong>Auditability</strong>: Retaining logs for bastion access, VPN usage, firewall events, and admin actions</li>
</ul>
<hr>
<h2>Architecture</h2>
<p>JUNKyard runs exclusively on <strong>S2-MT</strong> (<code>192.168.20.1</code>) and receives logs from all other VMs.</p>
<pre><code>┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  S1-APP  │  │  S1-DB   │  │  S1-FW   │  │  S2-FW   │  │  S2-JS   │
│10.0.10.1 │  │10.0.20.1 │  │pfSense   │  │pfSense   │  │192.168   │
│ rsyslog  │  │ rsyslog  │  │ syslog   │  │ syslog   │  │.10.10    │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │              │              │              │              │
     │         TCP/UDP 5514        │              │              │
     └──────────────┴──────────────┴──────────────┴──────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │  S2-MT (192.168.20.1)   │
                      │  JUNKyard Server        │
                      │  - TCP Syslog :5514     │
                      │  - UDP Syslog :5514     │
                      │  - HTTP API   :8080     │
                      │  - SQLite Database      │
                      │  - Web UI Dashboard     │
                      └─────────────────────────┘
</code></pre>
<h3>Log Sources and Transport</h3>

VM | IP | Method | Protocol
-- | -- | -- | --
S1-APP | 10.0.10.1 | rsyslog | TCP
S1-DB | 10.0.20.1 | rsyslog | TCP
S1-FW | 172.16.0.2 (tunnel IP) | pfSense remote syslog | UDP
S2-FW | 192.168.20.254 | pfSense remote syslog | UDP
S2-JS | 192.168.10.10 | rsyslog | TCP


<hr>
<h2>Access</h2>
<p>The JUNKyard web UI is accessible at:</p>
<pre><code>http://192.168.20.1:8080
</code></pre>
<p>Access requires being connected to the VPN. No direct WAN exposure is allowed.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Real-time statistics (total logs, errors, warnings, database size)</li>
<li>Full-text search across log messages</li>
<li>Filter by host, source, or log level</li>
<li>Auto-refresh every 5 seconds</li>
<li>Color-coded severity indicators</li>
</ul>
<hr>
<h2>Security Considerations</h2>
<ul>
<li>All log traffic is restricted to specific firewall rules with minimum necessary permissions (source, destination, and port locked down)</li>
<li>JUNKyard runs as a dedicated <code>junkyard</code> system user with no shell access</li>
<li>The web UI and API are only reachable via VPN</li>
<li>Log retention is set to 30 days by default</li>
<li>No credentials are required to access the web UI — restrict access via VPN and network segmentation</li>
</ul></body></html><!--EndFragment-->
</body>
</html># JUNKyard - Centralized Log Aggregation

JUNKyard is a lightweight, Go-based log aggregation system that replaces Elasticsearch for centralized log collection across S1 and S2. It provides a web UI, REST API, and full-text search across logs from all infrastructure VMs.

In the context of this project, JUNKyard primarily supports:
- **Visibility**: Knowing what is happening across S1 and S2
- **Security monitoring**: Detecting abnormal access or traffic patterns
- **Auditability**: Retaining logs for bastion access, VPN usage, firewall events, and admin actions

---

## Architecture

JUNKyard runs exclusively on **S2-MT** (`192.168.20.1`) and receives logs from all other VMs.

```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  S1-APP  │  │  S1-DB   │  │  S1-FW   │  │  S2-FW   │  │  S2-JS   │
│10.0.10.1 │  │10.0.20.1 │  │pfSense   │  │pfSense   │  │192.168   │
│ rsyslog  │  │ rsyslog  │  │ syslog   │  │ syslog   │  │.10.10    │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │             │             │
     │        TCP/UDP 5514       │             │             │
     └─────────────┴─────────────┴─────────────┴─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  S2-MT (192.168.20.1)   │
                    │  JUNKyard Server        │
                    │  - TCP Syslog :5514     │
                    │  - UDP Syslog :5514     │
                    │  - HTTP API   :8080     │
                    │  - SQLite Database      │
                    │  - Web UI Dashboard     │
                    └─────────────────────────┘
```

### Log Sources and Transport

| VM | IP | Method | Protocol |
|----|----|--------|----------|
| S1-APP | `10.0.10.1` | rsyslog | TCP |
| S1-DB | `10.0.20.1` | rsyslog | TCP |
| S1-FW | `172.16.0.2` (tunnel IP) | pfSense remote syslog | UDP |
| S2-FW | `192.168.20.254` | pfSense remote syslog | UDP |
| S2-JS | `192.168.10.10` | rsyslog | TCP |

> **Note:** pfSense machines send syslog via UDP even when a custom port is specified. JUNKyard listens on both TCP and UDP on port 5514 to handle this.

---

## Deployment

JUNKyard runs on **S2-MT** only. See the [[README](https://github.com/mr-andrej/junkyard)](https://github.com/mr-andrej/junkyard) for full installation instructions.

### Quick Start

```bash
git clone https://github.com/mr-andrej/junkyard.git
cd junkyard
go build -o bin/junkyard-server ./cmd/junkyard-server
sudo bash scripts/deploy-s2-mt.sh
```

### Verify

```bash
sudo systemctl status junkyard.service
junk health
```

---

## Per-VM Configuration

### Linux VMs (S1-APP, S1-DB, S2-JS)

Add the rsyslog forwarding rule and restart rsyslog:

```bash
sudo tee /etc/rsyslog.d/99-junkyard.conf > /dev/null <<'EOF'
*.* @@192.168.20.1:5514
EOF

sudo systemctl restart rsyslog
```

Verify the connection is established:

```bash
sudo netstat -tn | grep 5514
# Should show ESTABLISHED
```

> The double `@@` means TCP. A single `@` would use UDP.

### pfSense VMs (S1-FW, S2-FW)

Configure via the pfSense web UI:

**Status → System Logs → Settings → Remote Logging**

- **Enable Remote Logging**: ✅ checked
- **Remote log servers**: `192.168.20.1:5514`
- **Remote Syslog Contents**: Check `Everything` (or at minimum `System Events`, `Firewall Events`, `General Authentication Events`)
- Click **Save**

> pfSense sends syslog over UDP even when a custom port is specified. JUNKyard handles this natively via its UDP listener.

---

## Firewall Rules

The following firewall rules were required to allow log forwarding to S2-MT. All rules use destination `192.168.20.1` port `5514` TCP (or TCP/UDP for pfSense tunnel traffic).

### Site 1 pfSense (`5.196.50.51`)

#### OPT1 Interface (VLAN 10 — S1-APP)
| Protocol | Source | Destination | Port | Description |
|----------|--------|-------------|------|-------------|
| IPv4 TCP | `10.0.10.0/24` | `192.168.20.0/24` | `*` | Monitoring - Syslog vers S2-MT |

> This rule was already present as "Monitoring - Envoi logs vers Elasticsearch via tunnel".

#### OPT2 Interface (VLAN 20 — S1-DB)
| Protocol | Source | Destination | Port | Description |
|----------|--------|-------------|------|-------------|
| IPv4 TCP | `10.0.20.0/24` | `192.168.20.1/32` | `5514` | Syslog vers S2-MT |

> This rule was **added** to allow S1-DB to forward logs through the tunnel.

#### OpenVPN Interface (S1-FW self-originated traffic)
| Protocol | Source | Destination | Port | Description |
|----------|--------|-------------|------|-------------|
| IPv4 TCP/UDP | `172.16.0.0/30` | `192.168.20.1/32` | `5514` | Syslog S1-FW tunnel to S2-MT |

> Required because pfSense-originated traffic uses the tunnel IP `172.16.0.2`, not the VLAN IP.

### Site 2 pfSense (`5.196.45.7`)

#### OPT1 Interface (Bastion VLAN — S2-JS)
| Protocol | Source | Destination | Port | Description |
|----------|--------|-------------|------|-------------|
| IPv4 TCP | `192.168.10.0/24` | `192.168.20.1/32` | `5514` | Syslog S2-JS vers S2-MT |

#### OpenVPN Interface (inter-site tunnel traffic from S1)
| Protocol | Source | Destination | Port | Description |
|----------|--------|-------------|------|-------------|
| IPv4 TCP/UDP | `172.16.0.0/30` | `192.168.20.1/32` | `5514` | Syslog S1-FW tunnel vers S2-MT |

> Required to allow replies back to S1-FW's tunnel IP `172.16.0.2`.

---

## JUNKyard Modifications

The following changes were made to the JUNKyard source code beyond the original release:

### 1. UDP Syslog Support (`internal/ingestion/syslog.go`)

Added a UDP listener alongside the existing TCP listener on port 5514. This was required because pfSense sends syslog over UDP even when a custom port is specified.

### 2. pfSense Hostname Parsing Fix

The RFC 3164 syslog parser was updated to handle pfSense's log format, which omits the hostname field. When a process name is detected where a hostname is expected (identified by `[`, `/`, or `:` characters), the parser falls back to using the source IP address as the hostname.

### 3. IP-to-Hostname Resolution

A static hostmap was added to resolve source IPs to human-readable hostnames, since pfSense and tunnel traffic arrive from IPs rather than hostnames:

| IP | Hostname |
|----|----------|
| `10.0.10.1` | `s1-app` |
| `10.0.20.1` | `s1-db` |
| `10.0.10.254` / `172.16.0.2` | `s1-fw` |
| `192.168.20.254` | `s2-fw` |
| `192.168.10.10` | `s2-js` |
| `192.168.20.1` | `s2-mt` |

---

## Network Placement

| Component | Network Segment | Access |
|-----------|----------------|--------|
| JUNKyard Server | VLAN 20 Monitoring (`192.168.20.1`) | Admin via VPN only |
| Web UI | `http://192.168.20.1:8080` | Admin via VPN |
| Syslog Listener | Port `5514` TCP+UDP | All VMs via firewall rules above |

---

## Access

The JUNKyard web UI is accessible at:

```
http://192.168.20.1:8080
```

Access requires being connected to the VPN. No direct WAN exposure is allowed.

**Features:**
- Real-time statistics (total logs, errors, warnings, database size)
- Full-text search across log messages
- Filter by host, source, or log level
- Auto-refresh every 5 seconds
- Color-coded severity indicators

---

## Security Considerations

- All log traffic is restricted to specific firewall rules with minimum necessary permissions (source, destination, and port locked down)
- JUNKyard runs as a dedicated `junkyard` system user with no shell access
- The web UI and API are only reachable via VPN
- Log retention is set to 30 days by default
- No credentials are required to access the web UI — restrict access via VPN and network segmentation