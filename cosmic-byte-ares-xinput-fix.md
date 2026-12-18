# Cosmic Byte Ares Wired Controller — XInput & Rumble Fix on CachyOS

Self-contained technical record and disaster-recovery guide for getting the wired **Cosmic Byte Ares** (ShanWan chipset) into native **Xbox 360 / XInput mode (`045e:028e`, Blue LED, dual-motor rumble)** automatically on CachyOS Linux (Limine + `mkinitcpio` + dual kernels).

---

## 1. Overview & Symptoms

- **Hardware:** Cosmic Byte Ares Wired Controller (ShanWan / QIXIONG chipset, permanently attached USB cable).
- **Problem on Linux:** On CachyOS, the controller always settled into **Green LED / Android D-Input mode (`2563:0526`, `QIXIONG Gamepad`)** under `hid-generic`. In this mode, the MCU physically disables its vibration motors (`fftest` reports `0` force-feedback effects / `Function not implemented`, and raw HID rumble packets to EP `0x02 OUT` produce zero vibration).
- **Behavior on Windows:** Boots with **Blue LED (`045e:028e`, `Cosmic Byte Ares Wired Controller`)** under `xusb22.sys` with full XInput, analog triggers, and dual-motor force feedback.
- **Final Outcome:** Automatic switch to `045e:028e` (Blue LED) with built-in `xpad` + `ff_memless` driving both strong and weak rumble motors on **cold boot** and **hot-plug** across both `linux-cachyos-lts` (`6.18.68-1-cachyos-lts`) and `linux-cachyos` (`7.3.9-1-cachyos`).

---

## 2. Root Cause & Investigation Summary

### Raw Evidence Compared
- **Windows USBPcap capture:** `/home/void/Tweaks/gamepad/controller_capture.pcapng` (785,040 B, 11,206 packets).
- **Linux kernel logs:** `journalctl -k -b -o short-monotonic` / `dmesg`.

### Actual Mode-Switch Mechanism
On **both Windows and Linux**, the controller initially enumerates as a Nintendo Switch Pro Controller:
- **VID:PID:** `057e:2009` (`bcdDevice=0x0200`, `bInterfaceClass=0x03` HID, `wDescriptorLength=0x00cb` = 203 bytes).

What happens next determines which personality the firmware re-enumerates into:

| Step | Windows (`dev=1.5` in pcapng) | Linux (`usbcore` + `usbhid`) |
|---|---|---|
| Standard enum | `GET_DESCRIPTOR(Device, 18B)`, `Config (9B, 41B)`, `SET_CONFIGURATION(1)` | Same + `GET_DESCRIPTOR(String 0,1,2,3)` |
| HID idle | `21 0a 00 00 00 00 00 00` (`SET_IDLE 0`) | `21 0a 00 00 00 00 00 00` (`SET_IDLE 0`) |
| **HID Report Desc** | **`81 06 00 22 00 00 0b 01` (`wLength=0x010b` = 267 = `203 + 64`)** | **`81 06 00 22 00 00 cb 00` (`wLength=0x00cb` = 203 exact)** |
| Disconnect | Disconnects ~3.7 ms later | Disconnects ~1.4–1.7 ms later |
| Result | **Re-enumerates as `045e:028e` (XInput / Blue LED)** | **Re-enumerates as `2563:0526` (Android / Green LED)** |

The firmware uses **USB OS fingerprinting on `GET_DESCRIPTOR(HID Report)`**:
- Windows `hidusb.sys` always requests `wDescriptorLength + 64` bytes (`0x00cb + 0x40 = 0x010b` = 267). Seeing `wLength=0x010b`, the MCU disconnects and re-enumerates as `045e:028e`.
- Linux `usbhid` (`usbhid_parse()` in `drivers/hid/usbhid/hid-core.c`) requests exact `wDescriptorLength` (`0x00cb` = 203). Seeing exact `203`, the MCU identifies a non-Windows/Android host and drops into `2563:0526`.

### Refuted Theories & Why Userspace Approaches Failed
- **MS OS String Descriptor (`0xEE` / `MS_COMP_ID 0x0004`):** Refuted. Full scan of `controller_capture.pcapng` returned **0 hits** for `wValue=0x03EE` or `wIndex=0x0004/0x0005`.
- **"50–100 ms XUSB handshake watchdog":** Refuted. `xusb22.sys` vendor/LED packets only run *after* the controller has already switched to `045e:028e`.
- **Virtual XInput wrappers (`sc-controller`, `SawanTeja/Third-Party-Controller-Driver`, `replay_linux.py`):** Failed because once the chip locks into `2563:0526`, its motor power rails stay off regardless of packets sent to EP `0x02 OUT`.
- **Userspace `udev` + `pyusb` (Tier 2):** Ruled out by live timing measurement. With `usbhid.quirks=0x057e:0x2009:0x0004` blocking `usbhid`, `057e:2009` still self-disconnected **11.3–15.3 ms** after `SET_CONFIGURATION(1)` (`103.992s -> 104.004s`, `142.504s -> 142.520s`) — too fast for `udev` to spawn Python, requiring a kernel-space `probe()` hook (`<1 ms` dispatch, ~3 ms total handshake).

---

## 3. How the Fix Works (End-to-End Flow)

1. **Boot / Early Init:** `usbhid` is built-in (`CONFIG_USB_HID=y`), so `usbhid.quirks=0x057e:0x2009:0x0004` (`HID_QUIRK_IGNORE`) is passed on the kernel command line via Limine.
2. **Early Module Load:** `ares_xinput` is included in the initramfs (`MODULES=(amdgpu ares_xinput)` in `/etc/mkinitcpio.conf`) and listed in `/etc/modules-load.d/ares-xinput.conf`, so it is registered before USB devices settle on cold boot.
3. **USB Attach (`057e:2009`):** Controller enumerates as `057e:2009`. `usbhid` ignores it instead of sending `wLength=203`.
4. **Kernel `probe()`:** `ares_xinput` binds immediately, allocates a DMA-safe 267-byte buffer with `kmalloc(..., GFP_KERNEL)`, and sends:
   - `usb_control_msg`: `bmRequestType=0x21, bRequest=0x0a, wValue=0x0000, wIndex=0x0000, wLength=0` (`HID SET_IDLE 0`)
   - `usb_control_msg`: `bmRequestType=0x81, bRequest=0x06, wValue=0x2200, wIndex=0x0000, wLength=0x010b` (`GET_DESCRIPTOR HID Report, 267 B`)
   - Frees buffer and returns `-ENODEV`.
5. **Re-enumeration & Native `xpad`:** Controller disconnects from `057e:2009` ~3 ms later and re-attaches as **`045e:028e` (`Cosmic Byte Ares Wired Controller`)**. Built-in `xpad` + `ff_memless` bind natively, light up the **Blue LED**, and expose full analog triggers + dual-motor rumble.

---

## 4. Exact System Changes Made

### 4.1 `/etc/default/limine`
Added `usbhid.quirks=0x057e:0x2009:0x0004` to `KERNEL_CMDLINE[default]`. Backup saved at `/etc/default/limine.bak`.

```bash
ESP_PATH="/boot"
KERNEL_CMDLINE[default]+="quiet nowatchdog splash rw rootflags=subvol=/@ root=UUID=01201869-9fbc-4be9-96bd-af79956e038b usbhid.quirks=0x057e:0x2009:0x0004"
BOOT_ORDER="*, *lts, *fallback, Snapshots"
```

### 4.2 `/etc/modules-load.d/ares-xinput.conf`
```text
ares_xinput
```

### 4.3 `/etc/mkinitcpio.conf`
Added `ares_xinput` to `MODULES` for early cold-boot loading. Backup saved at `/etc/mkinitcpio.conf.bak`.

```bash
MODULES=(amdgpu ares_xinput)
```

### 4.4 `/usr/src/ares-xinput-0.1/ares_xinput.c`
*(Working copy also kept in `/home/void/Tweaks/gamepad/ares_xinput_kmod/`.)*

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/slab.h>
#include <linux/usb.h>

#define ARES_INIT_VID 0x057e
#define ARES_INIT_PID 0x2009
#define WIN_HID_REPORT_WLEN 0x010b /* 203 + 64 (Windows hidusb.sys fingerprint) */

static int ares_probe(struct usb_interface *intf, const struct usb_device_id *id)
{
	struct usb_device *udev = interface_to_usbdev(intf);
	u8 *buf;
	int ret;

	buf = kmalloc(WIN_HID_REPORT_WLEN, GFP_KERNEL);
	if (!buf)
		return -ENOMEM;

	dev_info(&intf->dev, "ares_xinput: triggering Windows XInput switch (wLength=0x%04x)\n",
		 WIN_HID_REPORT_WLEN);

	ret = usb_control_msg(udev, usb_sndctrlpipe(udev, 0),
			      0x0a, 0x21, 0x0000, 0x0000, NULL, 0, 500);
	dev_info(&intf->dev, "ares_xinput: SET_IDLE ret=%d\n", ret);

	ret = usb_control_msg(udev, usb_rcvctrlpipe(udev, 0),
			      0x06, 0x81, 0x2200, 0x0000, buf, WIN_HID_REPORT_WLEN, 500);
	dev_info(&intf->dev, "ares_xinput: GET_DESCRIPTOR(HID Report, 0x%04x) ret=%d\n",
		 WIN_HID_REPORT_WLEN, ret);

	kfree(buf);
	return -ENODEV;
}

static void ares_disconnect(struct usb_interface *intf)
{
}

static const struct usb_device_id ares_table[] = {
	{ USB_DEVICE(ARES_INIT_VID, ARES_INIT_PID) },
	{ }
};
MODULE_DEVICE_TABLE(usb, ares_table);

static struct usb_driver ares_driver = {
	.name       = "ares_xinput",
	.probe      = ares_probe,
	.disconnect = ares_disconnect,
	.id_table   = ares_table,
};

module_usb_driver(ares_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Cosmic Byte Ares XInput mode-switch trigger");
```

### 4.5 `/usr/src/ares-xinput-0.1/Makefile`
Auto-detects `CONFIG_CC_IS_CLANG=y` in `$(KDIR)/.config` so DKMS builds cleanly on both Clang/LTO CachyOS kernels (`7.3.9-1-cachyos`, passes `LLVM=1`) and GCC LTS kernels (`6.18.68-1-cachyos-lts`).

```makefile
obj-m += ares_xinput.o

KDIR ?= /lib/modules/$(shell uname -r)/build

ifeq ($(shell grep -q '^CONFIG_CC_IS_CLANG=y' $(KDIR)/.config 2>/dev/null && echo y),y)
LLVM_FLAGS := LLVM=1
endif

all:
	$(MAKE) $(LLVM_FLAGS) -C $(KDIR) M=$(CURDIR) modules

clean:
	$(MAKE) $(LLVM_FLAGS) -C $(KDIR) M=$(CURDIR) clean
```

### 4.6 `/usr/src/ares-xinput-0.1/dkms.conf`
```ini
PACKAGE_NAME="ares-xinput"
PACKAGE_VERSION="0.1"
BUILT_MODULE_NAME[0]="ares_xinput"
DEST_MODULE_LOCATION[0]="/updates/dkms"
AUTOINSTALL="yes"
MAKE[0]="make KDIR=/lib/modules/${kernelver}/build"
CLEAN="make clean"
```

---

## 5. Verification Results

### Kernel Switch Trace (`journalctl -k -b -o short-monotonic`)
Cold boot (`device number 3`) and hot-plug (`device number 5 -> 6`, ~3.0 ms handshake from `73.503022s` to `73.506009s`):

```text
[    5.403787] cachyos kernel: Command line: quiet nowatchdog splash rw rootflags=subvol=/@ root=UUID=01201869-9fbc-4be9-96bd-af79956e038b usbhid.quirks=0x057e:0x2009:0x0004
[    5.449193] cachyos kernel: usb 1-8: new full-speed USB device number 3 using xhci_hcd
[    5.450341] cachyos kernel: usb 1-8: New USB device found, idVendor=045e, idProduct=028e, bcdDevice= 1.10
[    5.450545] cachyos kernel: usb 1-8: Product: Cosmic Byte Ares Wired Controller
[    5.450647] cachyos kernel: usb 1-8: Manufacturer: ShanWan    
[    5.452063] cachyos kernel: usbcore: registered new interface driver ares_xinput
[    9.404879] void-rig-cachyos kernel: usbcore: registered new interface driver xpad
[   64.219015] void-rig-cachyos kernel: usb 1-8: USB disconnect, device number 3
[   73.140087] void-rig-cachyos kernel: usb 1-8: new full-speed USB device number 5 using xhci_hcd
[   73.492021] void-rig-cachyos kernel: usb 1-8: New USB device found, idVendor=057e, idProduct=2009, bcdDevice= 2.00
[   73.503022] void-rig-cachyos kernel: ares_xinput 1-8:1.0: ares_xinput: triggering Windows XInput switch (wLength=0x010b)
[   73.503278] void-rig-cachyos kernel: ares_xinput 1-8:1.0: ares_xinput: SET_IDLE ret=0
[   73.506009] void-rig-cachyos kernel: ares_xinput 1-8:1.0: ares_xinput: GET_DESCRIPTOR(HID Report, 0x010b) ret=203
[   73.509008] void-rig-cachyos kernel: usb 1-8: USB disconnect, device number 5
[   73.894058] void-rig-cachyos kernel: usb 1-8: new full-speed USB device number 6 using xhci_hcd
[   74.249048] void-rig-cachyos kernel: usb 1-8: New USB device found, idVendor=045e, idProduct=028e, bcdDevice= 1.10
[   74.249492] void-rig-cachyos kernel: usb 1-8: Product: Cosmic Byte Ares Wired Controller
[   74.249644] void-rig-cachyos kernel: usb 1-8: Manufacturer: ShanWan    
```

### DKMS, Loaded Modules & USB Device
```text
$ dkms status
ares-xinput/0.1, 6.18.68-1-cachyos-lts, x86_64: installed
ares-xinput/0.1, 7.3.9-1-cachyos, x86_64: installed

$ lsmod | grep -E 'ares_xinput|xpad|ff_memless'
xpad                   57344  0
ff_memless             24576  1 xpad
ares_xinput            12288  0

$ lsusb | grep 045e
Bus 001 Device 006: ID 045e:028e Microsoft Corp. Xbox360 Controller
```

### Force Feedback (`fftest`)
- Effect `#4` (Strong rumble / heavy left motor): **Verified working.**
- Effect `#5` (Weak rumble / light right motor): **Verified working.**
- LED indicator: **Solid Blue** on both cold boot and hot-plug.

---

## 6. Fresh Reinstall / Restore Procedure (Fish-Compatible)

Run on a fresh CachyOS install (Limine + `mkinitcpio`):

### Step 1: Install Build Dependencies
```fish
sudo pacman -S --needed base-devel dkms linux-cachyos-headers linux-cachyos-lts-headers linuxconsole
```

### Step 2: Create `/usr/src/ares-xinput-0.1/` Source Files
```fish
sudo mkdir -p /usr/src/ares-xinput-0.1

printf '%s\n' \
'// SPDX-License-Identifier: GPL-2.0
#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/slab.h>
#include <linux/usb.h>

#define ARES_INIT_VID 0x057e
#define ARES_INIT_PID 0x2009
#define WIN_HID_REPORT_WLEN 0x010b /* 203 + 64 (Windows hidusb.sys fingerprint) */

static int ares_probe(struct usb_interface *intf, const struct usb_device_id *id)
{
	struct usb_device *udev = interface_to_usbdev(intf);
	u8 *buf;
	int ret;

	buf = kmalloc(WIN_HID_REPORT_WLEN, GFP_KERNEL);
	if (!buf)
		return -ENOMEM;

	dev_info(&intf->dev, "ares_xinput: triggering Windows XInput switch (wLength=0x%04x)\n",
		 WIN_HID_REPORT_WLEN);

	ret = usb_control_msg(udev, usb_sndctrlpipe(udev, 0),
			      0x0a, 0x21, 0x0000, 0x0000, NULL, 0, 500);
	dev_info(&intf->dev, "ares_xinput: SET_IDLE ret=%d\n", ret);

	ret = usb_control_msg(udev, usb_rcvctrlpipe(udev, 0),
			      0x06, 0x81, 0x2200, 0x0000, buf, WIN_HID_REPORT_WLEN, 500);
	dev_info(&intf->dev, "ares_xinput: GET_DESCRIPTOR(HID Report, 0x%04x) ret=%d\n",
		 WIN_HID_REPORT_WLEN, ret);

	kfree(buf);
	return -ENODEV;
}

static void ares_disconnect(struct usb_interface *intf)
{
}

static const struct usb_device_id ares_table[] = {
	{ USB_DEVICE(ARES_INIT_VID, ARES_INIT_PID) },
	{ }
};
MODULE_DEVICE_TABLE(usb, ares_table);

static struct usb_driver ares_driver = {
	.name       = "ares_xinput",
	.probe      = ares_probe,
	.disconnect = ares_disconnect,
	.id_table   = ares_table,
};

module_usb_driver(ares_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Cosmic Byte Ares XInput mode-switch trigger");' \
| sudo tee /usr/src/ares-xinput-0.1/ares_xinput.c >/dev/null

printf '%s\n' \
'obj-m += ares_xinput.o' \
'' \
'KDIR ?= /lib/modules/$(shell uname -r)/build' \
'' \
'ifeq ($(shell grep -q \'^CONFIG_CC_IS_CLANG=y\' $(KDIR)/.config 2>/dev/null && echo y),y)' \
'LLVM_FLAGS := LLVM=1' \
'endif' \
'' \
'all:' \
'	$(MAKE) $(LLVM_FLAGS) -C $(KDIR) M=$(CURDIR) modules' \
'' \
'clean:' \
'	$(MAKE) $(LLVM_FLAGS) -C $(KDIR) M=$(CURDIR) clean' \
| sudo tee /usr/src/ares-xinput-0.1/Makefile >/dev/null

printf '%s\n' \
'PACKAGE_NAME="ares-xinput"' \
'PACKAGE_VERSION="0.1"' \
'BUILT_MODULE_NAME[0]="ares_xinput"' \
'DEST_MODULE_LOCATION[0]="/updates/dkms"' \
'AUTOINSTALL="yes"' \
'MAKE[0]="make KDIR=/lib/modules/${kernelver}/build"' \
'CLEAN="make clean"' \
| sudo tee /usr/src/ares-xinput-0.1/dkms.conf >/dev/null
```

### Step 3: Build & Install via DKMS for All Installed Kernels
```fish
sudo dkms add -m ares-xinput -v 0.1
for k in (ls /lib/modules/)
    sudo dkms install -m ares-xinput -v 0.1 -k $k
end
dkms status
```

### Step 4: Configure Kernel Quirk, Early Initramfs Load & Limine
```fish
# Persist module load
echo "ares_xinput" | sudo tee /etc/modules-load.d/ares-xinput.conf >/dev/null

# Add usbhid quirk to /etc/default/limine (check file first if UUID differs)
sudo cp /etc/default/limine /etc/default/limine.bak
sudo sed -i '/^KERNEL_CMDLINE\[default\]+=/ s/"$/ usbhid.quirks=0x057e:0x2009:0x0004"/' /etc/default/limine

# Add ares_xinput to /etc/mkinitcpio.conf MODULES=(...)
sudo cp /etc/mkinitcpio.conf /etc/mkinitcpio.conf.bak
sudo sed -i '/^MODULES=(/ s/)/ ares_xinput)/' /etc/mkinitcpio.conf

# Rebuild initramfs for all kernels and sync Limine
sudo limine-mkinitcpio
sudo limine-update
```

### Step 5: Reboot & Test
```fish
# After reboot:
lsusb | grep 045e
lsmod | grep -E 'ares_xinput|xpad|ff_memless'
fftest /dev/input/by-id/*event-joystick*
```

---

## 7. Rollback / Uninstall & Known Caveats

### Full Rollback (Fish-Compatible)
```fish
sudo dkms remove -m ares-xinput -v 0.1 --all
sudo rm -rf /usr/src/ares-xinput-0.1 /etc/modules-load.d/ares-xinput.conf
sudo sed -i 's/ usbhid\.quirks=0x057e:0x2009:0x0004//g' /etc/default/limine
sudo sed -i 's/ ares_xinput//g' /etc/mkinitcpio.conf
sudo limine-mkinitcpio
sudo limine-update
```
*(Or restore directly from `/etc/default/limine.bak` and `/etc/mkinitcpio.conf.bak`, then run `sudo limine-mkinitcpio && sudo limine-update`.)*

### Known Caveats
- **Genuine Nintendo Switch Pro Controller conflict:** `usbhid.quirks=0x057e:0x2009:0x0004` prevents `usbhid` (and `hid-nintendo`) from binding to any wired USB device using VID:PID `057e:2009`. If you ever plug in a genuine wired Nintendo Switch Pro Controller, remove that quirk (or narrow the driver to match a device-specific descriptor/serial before returning `-ENODEV`).
- **Secure Boot:** Currently disabled on this machine. If Secure Boot is later enabled, enroll `/var/lib/dkms/mok.pub` via `mokutil --import /var/lib/dkms/mok.pub` so the DKMS-signed `ares_xinput.ko.zst` loads cleanly.
- **Harmless DKMS notice:** `Deprecated feature: CLEAN (/usr/src/ares-xinput-0.1/dkms.conf)` is informational only in DKMS 3.5+; removing the `CLEAN=` line silences it if desired.
