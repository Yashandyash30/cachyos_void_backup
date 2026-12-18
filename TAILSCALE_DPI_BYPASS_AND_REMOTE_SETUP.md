# Cross-Campus Remote Setup & Tailscale DPI Bypass Guide

This document records the exact cause, diagnostics, implemented fix, and future replication steps for the remote connection environment between the Laptop (`void`) and Host PC (`void-pc`) across different institutional campuses (Manora Peak and Devsthal Observatory).

---

## 1. Incident & Problem Statement

### Symptoms
When moving from **Manora campus** to **Devsthal campus**:
1. `sshpc`, `jumppc`, and `jumppcz` failed with connection timeouts.
2. File manager (Dolphin) could not access network mounts (`/mnt/PC_Home`, `/mnt/PC_Storage`).
3. Tailscale dropped to `unexpected state: NoState` with repeated errors:
   ```text
   fetch control key: Get "https://controlplane.tailscale.com/key?v=148": EOF
   ```
4. Local IP fallback (`172.21.0.174`) failed.

---

## 2. Root Cause Analysis

### Cause 1: Cross-Campus Physical Separation
- The Host PC (`void-pc`) resides at Manora campus.
- The Laptop moves between Manora campus and Devsthal campus.
- Private subnet IP addresses (e.g., `172.21.0.174`) **do not route across campuses over the internet**. Only Tailscale provides the encrypted overlay network bridging the two sites.

### Cause 2: Deep Packet Inspection (DPI) by Devsthal ISP (RailTel)
At Devsthal campus, internet access is provided via RailTel. RailTel deploys a middlebox firewall that performs Deep Packet Inspection (DPI) on outgoing TLS traffic:
- When a client initiates a TLS handshake with Server Name Indication (SNI) matching `tailscale.com` or `controlplane.tailscale.com`, the middlebox intercepts the plain text ClientHello packet and immediately terminates the connection with a `TCP RST` / `FIN`.
- Standard web traffic (Google, GitHub, Cloudflare) works normally because their SNIs are not on the blocklist.
- Because `tailscaled` could not complete the TLS handshake with `controlplane.tailscale.com`, it could not fetch machine keys or peer maps, causing Tailscale to fail completely.

### Cause 3: Dynamic DHCP IP Shifts on Local LAN
At Manora campus, the local router frequently reassigns the PC's IP via DHCP (`172.21.0.174`, `172.21.1.25`, `172.21.2.26`, etc.). Hardcoded IP addresses in `~/.ssh/config` or shell functions break whenever the lease changes.

---

## 3. Diagnostic Proof

Direct network testing verified the middlebox behavior:

| Destination IP | SNI Header Sent | Test Result | Analysis |
| :--- | :--- | :--- | :--- |
| `1.1.1.1:443` | `cloudflare.com` | **Success** (TLS 1.3 negotiated) | Normal TLS traffic passes untouched |
| `1.1.1.1:443` | `tailscale.com` | **Killed** (`unexpected EOF while reading`) | Firewall inspects the SNI string, not the destination IP |
| `192.200.0.114:443` | `controlplane.tailscale.com` | **Killed** (`unexpected EOF while reading`) | Real Tailscale control plane blocked |
| `192.200.0.114:443` (via `--tlsrec 2`) | `controlplane.tailscale.com` | **Success** (`HTTP/2 302`, Keys received) | TLS record splitting defeats the DPI parser |

---

## 4. The Solution Architecture

To achieve zero-failure, persistent connectivity across all locations:

1. **Lightweight Local DPI Circumvention (`ciadpi` / ByeDPI)**:
   - Runs locally in user space on `127.0.0.1:1080` via systemd user service.
   - Uses `--tlsrec 2` to split the TLS ClientHello into two standard-compliant TLS records at offset 2.
   - The middlebox fails to find the unfragmented SNI string; the Tailscale control plane server receives valid TLS and completes the handshake.
   - Resource usage: ~1.2 MB RAM, 0% CPU. Does **not** route general internet traffic.

2. **Tailscale Upstream Proxy Routing**:
   - `tailscaled` is configured with `ALL_PROXY="socks5h://127.0.0.1:1080"`.
   - Tailscale routes only HTTPS control plane handshakes through the local proxy.
   - WireGuard peer-to-peer data tunnels remain direct and run at native hardware speed.

3. **Dynamic Local LAN Resolution via mDNS**:
   - The PC broadcasts its presence via Avahi / mDNS as `void-pc.local`.
   - `~/.ssh/config` and `_get_pc_ip.fish` probe `void-pc.local` first. When both machines are on the same local LAN, connection is direct without depending on static IPs.

---

## 5. What Was Implemented

### 5.1 ByeDPI Binary
Installed standalone binary:
```bash
~/.local/bin/ciadpi
```

### 5.2 Systemd User Service (`~/.config/systemd/user/ciadpi.service`)
```ini
[Unit]
Description=ByeDPI / Ciadpi DPI Circumvention SOCKS5 Proxy
After=network.target

[Service]
Type=simple
ExecStart=%h/.local/bin/ciadpi -i 127.0.0.1 -p 1080 --tlsrec 2
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```
Enabled and running:
```bash
systemctl --user enable --now ciadpi.service
```

### 5.3 Tailscale Daemon Proxy Configuration (`/etc/default/tailscaled`)
Added upstream proxy definition:
```bash
ALL_PROXY="socks5h://127.0.0.1:1080"
```
Command to apply:
```bash
echo 'ALL_PROXY="socks5h://127.0.0.1:1080"' | sudo tee -a /etc/default/tailscaled
sudo systemctl restart tailscaled
```

### 5.4 Dynamic Fish IP Helper (`~/.config/fish/functions/_get_pc_ip.fish`)
```fish
function _get_pc_ip
    # 1. Check local mDNS hostname (dynamically tracks DHCP IP on same LAN)
    if nc -z -w 1 void-pc.local 22 2>/dev/null
        echo "void-pc.local"
    # 2. Check static/last known LAN IP
    else if nc -z -w 1 172.21.0.174 22 2>/dev/null
        echo "172.21.0.174"
    # 3. Fallback to Tailscale IP (works across campuses / internet)
    else
        echo "100.117.73.75"
    end
end
```

### 5.5 Dynamic SSH Configuration (`~/.ssh/config`)
```ssh-config
# Fast local LAN connection via mDNS (resolves dynamic DHCP IP automatically)
Match host pc,voidpc,void-pc,100.117.73.75 exec "nc -z -w 1 void-pc.local 22 2>/dev/null"
    HostName void-pc.local
    User void
    IdentityFile ~/.ssh/id_ed25519

# Fallback to Tailscale IP
Host pc voidpc void-pc
    HostName 100.117.73.75
    User void
    IdentityFile ~/.ssh/id_ed25519
    ConnectTimeout 3
```

---

## 6. Future Disaster Recovery & Replication Steps

If reinstalling the system or setting up another machine:

### Step 1: Install Dependencies
```bash
sudo pacman -S --needed fish openssh openbsd-netcat xpra zellij samba cifs-utils avahi
sudo systemctl enable --now avahi-daemon
```

### Step 2: Set Up `ciadpi` (ByeDPI)
```bash
mkdir -p ~/.local/bin
curl -L -s https://github.com/hufrea/byedpi/releases/download/v0.17.3/byedpi-17.3-x86_64.tar.gz | tar -xz -C /tmp
mv /tmp/ciadpi-x86_64 ~/.local/bin/ciadpi
chmod +x ~/.local/bin/ciadpi
```

### Step 3: Enable the Background Service
Create `~/.config/systemd/user/ciadpi.service`:
```ini
[Unit]
Description=ByeDPI / Ciadpi DPI Circumvention SOCKS5 Proxy
After=network.target

[Service]
Type=simple
ExecStart=%h/.local/bin/ciadpi -i 127.0.0.1 -p 1080 --tlsrec 2
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```
Start the service:
```bash
systemctl --user daemon-reload
systemctl --user enable --now ciadpi.service
```

### Step 4: Configure Tailscaled
```bash
echo 'ALL_PROXY="socks5h://127.0.0.1:1080"' | sudo tee -a /etc/default/tailscaled
sudo systemctl daemon-reload
sudo systemctl restart tailscaled
```

### Step 5: Verify Connectivity
```bash
tailscale status
ssh pc "hostname"
```
