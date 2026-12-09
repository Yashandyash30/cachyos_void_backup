# Persistent Wireless ADB Over Tailscale (`voidphone` + CachyOS PC)

This guide covers keeping `adb` connected between `void-rig-cachyos` and `voidphone` (`Redmi_Note_10_Lite`, Tailscale IP `100.103.187.97`) across screen locks, phone reboots, and PC reboots, including PhoneBox wireless updates.

## Why Android Wireless Debugging Drops

Android's built-in Wireless Debugging assigns a random port (such as `40337`) and tears down the listener when the screen locks or network state changes. Running `adbd` on fixed TCP port `5555` avoids port changes, and Tailscale keeps the IP (`100.103.187.97`) constant.

On the PC side, the `adb` daemon does not save TCP targets across PC reboots or `adb kill-server`. A systemd user timer on the PC handles reconnection automatically.

---

## 1. Phone Setup (`voidphone`)

Connect over SSH from the PC (`ssh -p 8022 u0_a183@100.103.187.97`) or run directly in Termux:

1. Persist the TCP port property across reboots:

```sh
su -c "setprop persist.adb.tcp.port 5555"
```

2. Ensure `/data/adb/service.d/termux_services.sh` (executable Magisk boot script) sets `service.adb.tcp.port` and restarts `adbd` on every boot:

```sh
setprop service.adb.tcp.port 5555
stop adbd
start adbd
```

3. Verify on the phone that `adbd` is listening on `5555`:

```sh
getprop service.adb.tcp.port
getprop persist.adb.tcp.port
su -c "ss -tlnp | grep 5555"
```

Expected output:

- Both properties return `5555`.
- `ss` shows `LISTEN ... *:5555 ... users:(("adbd",...))`.

---

## 2. PC Auto-Connect Setup (`void-rig-cachyos`)

### Systemd User Service

Create `/home/void/.config/systemd/user/adb-voidphone.service`:

```ini
[Unit]
Description=Connect ADB to voidphone over Tailscale
After=network-online.target

[Service]
Type=oneshot
TimeoutStartSec=10
ExecStart=/bin/sh -c 'adb devices | grep -q "^100\\.103\\.187\\.97:5555[[:space:]]*device$" && exit 0; adb disconnect 100.103.187.97:5555 >/dev/null 2>&1 || true; adb connect 100.103.187.97:5555'
```

If `100.103.187.97:5555` is already listed as `device`, the script exits immediately. If it is missing or stuck as `offline`, it clears the stale entry and reconnects.

### Systemd User Timer

Create `/home/void/.config/systemd/user/adb-voidphone.timer`:

```ini
[Unit]
Description=Keep ADB connected to voidphone

[Timer]
OnBootSec=15s
OnUnitActiveSec=60s

[Install]
WantedBy=timers.target
```

Enable and start the timer:

```sh
systemctl --user daemon-reload
systemctl --user enable --now adb-voidphone.timer
systemctl --user start adb-voidphone.service
```

---

## 3. PhoneBox Configuration

PhoneBox ignores serials listed in `ignoredDeviceSerials` inside `/home/void/.config/PhoneBox/config.json`. Make sure `"100.103.187.97:5555"` is not in that array:

```json
"ignoredDeviceSerials": []
```

Restart PhoneBox if you edit `config.json`:

```sh
systemctl --user restart phonebox.service
```

Note: If PhoneBox logs `USB: The phone is charging but has no USB data connection`, the USB cable or port is power-only. That warning does not affect wireless ADB once `100.103.187.97:5555` is attached.

---

## 4. Verification & Troubleshooting

Check PC ADB connection:

```sh
adb devices -l
```

Expected output:

```text
List of devices attached
100.103.187.97:5555    device product:lineage_miatoll model:Redmi_Note_10_Lite device:curtana transport_id:1
```

Check timer and service state:

```sh
systemctl --user status adb-voidphone.timer adb-voidphone.service --no-pager
journalctl --user -u adb-voidphone.service -n 20 --no-pager
```

Manual reconnect if needed immediately after PC boot or network switch:

```sh
systemctl --user start adb-voidphone.service
```
