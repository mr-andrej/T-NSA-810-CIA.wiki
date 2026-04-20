This is a runbook for ticket # 54

## Step 0 Install the Ubuntu on application VM
Just follow the installation prompt but don't forget to eject the ISO before rebooting.
In Proxmox:
Click on the S1-APP VM
Go to the Hardware tab
Find the CD/DVD Drive entry
Click on it and select "Do Not Use any media" (or eject/remove the ISO)

You need access to the S1-APP VM terminal. You can get there through the Proxmox console the same way you accessed pfSense — log into Proxmox, find the S1-APP VM, and open its console.

## Step 1 — Check the current network state

Once you're in the terminal, run:

bash

```bash
ip addr show
```

## Step 2 — Edit the network configuration file**

Ubuntu 20.04+ uses Netplan for network configuration. The config file is here:

bash

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

yaml

```yaml
network:
  version: 2
  ethernets:
    enp6s18:
      addresses:
        - 10.0.10.1/24
      gateway4: 10.0.10.254
      nameservers:
        addresses:
          - 10.0.10.254
        search:
          - site1.internal
```

## Step 3 — Apply the configuration

bash

```bash
sudo netplan apply
```

## Step 4 — Verify it worked

bash

```bash
ip addr show ens18
```

You should see `10.0.10.1/24` assigned.

Then test the gateway is reachable:

bash

```bash
ping 10.0.10.254
```

And test DNS resolution:

bash

```bash
ping firewall.site1.internal
```
