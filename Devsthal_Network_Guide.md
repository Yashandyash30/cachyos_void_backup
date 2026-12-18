# Devsthal Campus Network & Hotspot Guide

Quick reference for toggling Devsthal modes (Tailscale + Cloudflare WARP via `void-pc` exit node, or Tailscale-only on direct Wi-Fi) with an adaptive `void_wifi` hotspot.

---

## 1. Quick Commands

Run `devsthal` in any terminal for the interactive `fzf` menu, or use direct shortcuts:

| Command | What It Does |
| :--- | :--- |
| `devsthal` | Interactive terminal menu (`fzf`) with live Mode & Hotspot status |
| `devsthal warp` | **Tailscale + Cloudflare WARP** (routes all internet via `void-pc` exit node; bypasses `172.20.0.0/16` so campus LAN sites like `172.20.2.67` still work) |
| `devsthal warp-hotspot` | Same as `devsthal warp` + starts `void_wifi` hotspot sharing **WARP + Tailscale** |
| `devsthal ts` | **Tailscale ONLY (no Cloudflare)** — direct Devsthal Wi-Fi for internet, Tailscale active for `100.x.x.x` (`sshpc`, Dolphin, etc.) |
| `devsthal ts-hotspot` | Same as `devsthal ts` + starts `void_wifi` hotspot sharing **Direct Wi-Fi + Tailscale** |
| `devsthal hotspot` | Toggle `void_wifi` hotspot (automatically adapts to current mode — WARP or Tailscale-only) |
| `devsthal off` | **Leaving Devsthal / Back at Manora**: stops hotspot, clears exit node, removes campus route rule |
| `devsthal qr` | Show scannable QR code for `void_wifi` |
| `devsthal status` | Show Mode, Hotspot target, `ciadpi`, and Cloudflare `warp=on/off` trace |

---

## 2. What Does Using `void-pc` as an Exit Node Mean?

- **Without Exit Node (`devsthal ts` / Tailscale ONLY)**: Tailscale only tunnels traffic to your own `100.x.x.x` devices (`void-pc`, `void-rig-cachyos`, phone). Regular internet goes straight out Devsthal Wi-Fi (RailTel).
- **With `void-pc` as Exit Node (`devsthal warp` / Tailscale + Cloudflare)**: **All** laptop internet traffic (browser, apps, and `void_wifi` hotspot devices) is encrypted over Tailscale to `void-pc` at Manora campus, then exits through `void-pc`'s already-connected **Cloudflare WARP**.
- **Why**: RailTel at Devsthal blocks Cloudflare WARP directly (both MASQUE SNI and WireGuard data). Routing through `void-pc` gives full WARP (`warp=on`) on laptop and mobile without fighting RailTel's WARP block.
- **Campus LAN bypass**: `devsthal warp` automatically adds `ip rule add to 172.20.0.0/16 lookup main priority 5200` so local Devsthal pages (`http://172.20.2.67/live.html`, etc.) stay reachable even when WARP exit node is ON.

---

## 3. Mobile & Tablet Hotspot (`void_wifi`)

- **SSID**: `void_wifi` | **Password**: `void@123` (or scan QR via `devsthal qr`)
- Hotspot adapts automatically when you switch modes:
  - In `devsthal warp` → phone/tablet gets **Cloudflare WARP + Tailscale** (official Tailscale app connects normally).
  - In `devsthal ts` → phone/tablet gets **Direct Devsthal Wi-Fi + Tailscale `100.x.x.x` access** (no Cloudflare WARP).

---

## 4. Files Involved

- `~/.config/fish/functions/devsthal.fish` — Main toggle & interactive TUI
- `~/.config/fish/functions/hotspot.fish` — Concurrent `create_ap` hotspot (`void_wifi` / `void@123`, 802.11n/ac + MSS clamp)
- `~/.config/systemd/user/ciadpi.service` — Background DPI bypass proxy for Tailscale (`127.0.0.1:1080`, `--tlsrec 2`)
- `/etc/default/tailscaled` — `ALL_PROXY="socks5h://127.0.0.1:1080"`
