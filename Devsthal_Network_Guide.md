# Devsthal Campus Network & Hotspot Guide

Quick reference for toggling Devsthal bypass mode (Cloudflare WARP via `void-pc` + `void_wifi` hotspot) and reverting to normal at Manora campus.

---

## 1. Quick Commands

Run `devsthal` in any terminal to open the interactive menu, or use direct shortcuts:

| Command | What It Does |
| :--- | :--- |
| `devsthal` | Open interactive terminal menu (`fzf`) with live status |
| `devsthal on` | **Arriving at Devsthal**: ensures `ciadpi` is running, routes traffic through `void-pc` (WARP exit node), and starts `void_wifi` hotspot with QR code |
| `devsthal vpn` | Routes laptop through `void-pc` WARP exit node only (no hotspot) |
| `devsthal off` | **Leaving Devsthal / Back at Manora**: stops `void_wifi` hotspot and clears exit node (reverts to normal internet) |
| `devsthal hotspot` | Toggle `void_wifi` hotspot only |
| `devsthal qr` | Show scannable QR code for `void_wifi` |
| `devsthal status` | Show Exit Node, Hotspot, `ciadpi`, and Cloudflare `warp=on/off` status |

---

## 2. Mobile & Tablet Setup at Devsthal

Connect phone/tablet to laptop hotspot:
- **SSID**: `void_wifi`
- **Password**: `void@123`
- *(Or scan the QR code shown by `devsthal on` / `devsthal qr`)*

While connected to `void_wifi`:
- **Cloudflare WARP is shared automatically** (no WARP app needed on phone/tablet).
- **Official Tailscale app connects normally** (RailTel DPI is bypassed).
- `void-pc` (`100.117.73.75`) and `void-rig-cachyos` (`100.106.197.11`) are directly reachable even with mobile Tailscale turned off.

---

## 3. How It Works (Why This Setup Exists)

At Devsthal campus, RailTel DPI blocks:
1. **Tailscale control plane** (`controlplane.tailscale.com` SNI) → bypassed locally by `ciadpi.service` (`127.0.0.1:1080`, `--tlsrec 2`) configured in `/etc/default/tailscaled`.
2. **Cloudflare WARP** (blocks MASQUE SNI `consumer-masque.cloudflareclient.com` and drops WireGuard tunnel data) → bypassed by routing laptop traffic through **`void-pc`** at Manora campus as a Tailscale Exit Node (`void-pc` has healthy WARP).
3. **Concurrent Wi-Fi Hotspot** (`create_ap` on `ap0`) → broadcasts 5 GHz 802.11n/ac `void_wifi` without disconnecting `ARIES-WIFI` on `wlan0`, with NAT (`MASQUERADE`) + TCP MSS clamping on `tailscale0` to prevent MTU stalls.

---

## 4. Files Involved

- [`~/.config/fish/functions/devsthal.fish`](file:///home/void/.config/fish/functions/devsthal.fish) — Main toggle & interactive TUI
- [`~/.config/fish/functions/hotspot.fish`](file:///home/void/.config/fish/functions/hotspot.fish) — Concurrent `create_ap` hotspot (`void_wifi` / `void@123`) + MSS clamping
- [`~/.config/systemd/user/ciadpi.service`](file:///home/void/.config/systemd/user/ciadpi.service) — Background DPI bypass proxy for Tailscale
- `/etc/default/tailscaled` — `ALL_PROXY="socks5h://127.0.0.1:1080"`
- Backup copies in `/home/void/cachyos_void_backup/`

---

## 5. Quick Troubleshooting

- **Check if WARP is active**: `curl -s https://www.cloudflare.com/cdn-cgi/trace | grep warp` (should show `warp=on` when `devsthal on`/`vpn` is active).
- **Hotspot feels slow**: run `hotspot off && hotspot on` to re-apply 802.11n/ac + MSS clamp.
- **Tailscale won't connect at Devsthal**: check `systemctl --user status ciadpi.service` (must be `active`).
- **Don't run `warp-cli connect` on laptop at Devsthal** — RailTel drops WARP data packets and breaks internet until `warp-cli disconnect`. Use `devsthal on` / `devsthal vpn` instead.
