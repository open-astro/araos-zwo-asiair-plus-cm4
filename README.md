# AraOS for ZWO ASIAIR Plus (CM4)

<img src="docs/araos-logo.png" alt="AraOS logo" width="240">

AraOS for the **ZWO ASIAIR Plus** (first-generation, Raspberry Pi
CM4 based): a
[Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)
(arm64, no GUI, Debian 13 "Trixie") based image with the ASIAIR Plus's
power and USB hardware enabled, a WiFi access point, and everything ready
for [AlpacaBridge](https://github.com/open-astro/AlpacaBridge).

> ⚠️ **CM4 model only.** This image is for the first-generation, Raspberry
> Pi CM4-based ASIAIR Plus. It will **not** work on the Rockchip (RK3568)
> ASIAIR Plus revisions.

Everything from the
[ASIAIR Plus (CM4) install guide](https://www.openastro.net/docs/sbc-install/zwo-asiair-plus-cm4)
is baked into the image:

- **12V power outputs** - GPIO 12, 13, 26, 18 driven high at boot via
  `config.txt`, so the DC outputs are live from power-on.
- **USB ports** - the Renesas uPD72020x xHCI firmware
  (`renesas_usb_fw.mem`) is preinstalled and built into the initramfs, so
  the USB 3.0 ports behind the ASIAIR's Renesas xhci-pci controller work
  out of the box.
- **Buzzer** - the AraOS jingle plays on the piezo (GPIO 19, same as
  the ASIAIR Pro) once the board is up, so you know it's ready without a
  screen (`/usr/local/sbin/openastro-beep`).

## Supported hardware

| Device | Kernel | Status |
|--------|--------|--------|
| ZWO ASIAIR Plus (Pi CM4) | Raspberry Pi OS stock | ✅ Tested and working |

> **ZWO EAF/EFW:** the stock Raspberry Pi OS kernel ships with HIDRAW
> enabled, and the image bakes in a udev rule granting device access, so ZWO
> HID accessories should work out of the box.

## Install

The ASIAIR Plus's OS lives on the CM4's 32 GB eMMC, reached over USB with
[rpiboot](https://github.com/raspberrypi/usbboot). The
[`flash/`](flash/) scripts (Linux, macOS, Windows) handle the whole
workflow: install rpiboot, **back up the stock ZWO ASIAIR OS**, flash the
AraOS image, and restore the stock backup later if you want.

> ⚠️ **Back up first.** The stock ZWO ASIAIR OS is not available for
> download anywhere - the backup the script makes is your *only* way back
> to stock. Keep the `images/asiair-stock-backup-*` file somewhere safe.

### 1. Get the scripts

Clone this repository (or use **Code → Download ZIP** on GitHub and
extract it):

```bash
git clone https://github.com/open-astro/araos-zwo-asiair-plus-cm4.git
cd araos-zwo-asiair-plus-cm4
```

### 2. Put the ASIAIR Plus in USB boot mode

<img src="docs/asiair-plus-boot-mode.webp" alt="ASIAIR Plus CM4 with the boot pads shorted by a paperclip, USB-C data cable, and 12V power connected" width="500">

1. Unplug the ASIAIR Plus (no power).
2. Open the case and short the two **nRPIBOOT boot pads** on the carrier
   board with a paperclip or jumper wire. Keep them shorted.
3. Connect a **USB-A (computer) to USB-C (ASIAIR Plus)** data cable - a
   charge-only cable won't work.
4. Connect **12V DC power**. Unlike most CM4 boards, the ASIAIR Plus does
   **not** power up from the USB cable alone.

The script pauses and walks you through this, so you can also start the
script first and follow its prompts.

### 3. Install rpiboot (macOS only)

On macOS, install rpiboot with [Homebrew](https://brew.sh) before running the
script (or let the script install it for you):

```bash
brew install rpiboot
```

### 4. Run the flash script

**Linux / macOS:**

```bash
cd flash
./openastro-flash.sh
```

**Windows:** open **PowerShell as Administrator** (Start menu → type
*PowerShell* → right-click → *Run as administrator*), change to the
repository folder, and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\flash\openastro-flash.ps1
```

(`-ExecutionPolicy Bypass` lets Windows run the script without changing any
system-wide settings.)

Both show the same menu:

```
  1) Backup  - save the stock ZWO ASIAIR OS from the eMMC (do this first!)
  2) Flash   - write the OpenAstro image to the eMMC
  3) Restore - write a stock backup back to the eMMC
```

Run **1) Backup** first, then **2) Flash**. Unplug and replug the USB
cable and power between runs (keep the pads shorted) so the board re-enters
boot mode - Flash also offers to make the backup for you if none exists.

Everything else is automatic: rpiboot installs on first use, Flash
downloads the latest release image (checksum-verified) if it isn't already
in `images/`, and every write is verified by reading it back off the eMMC.
Wait for **"Verification PASSED"**.

**Windows notes:**

- rpiboot comes from the official Raspberry Pi installer - accept its
  driver prompts. If the USB boot driver didn't install, the script
  installs it for you.
- The release image is `.xz`, which Windows can't open natively. The
  script uses the `xz.exe` that ships with
  [Git for Windows](https://git-scm.com/download/win), or
  [7-Zip](https://www.7-zip.org) - install either one if you have neither.
  The image is decompressed on the fly straight onto the eMMC; no extra
  disk space is needed.
- While the script runs it suppresses Windows' *"You need to format the
  disk"* popup. If one appears anyway, click **Cancel** - never Format.
  Windows just can't read the Linux partitions.

See [`flash/README.md`](flash/README.md) for more detail.

### 5. Boot AraOS

Disconnect USB, **remove the paperclip/jumper**, and power-cycle. The 12V
outputs and USB ports come up with the board, and the buzzer plays the
AraOS jingle when it's ready.

To go back to stock later, enter boot mode the same way and choose
**3) Restore**.

## First boot defaults

| Setting | Value |
|---------|-------|
| Hostname | `openastro` (`openastro.local` via mDNS) |
| Login | `astro` / `astro` - **change immediately:** `passwd` |
| WiFi AP | `OpenAstro-XXXX` (2.4 GHz, ch 6), password `12345678` |
| AP address | `172.24.1.1` (DHCP for clients) |
| Ethernet | DHCP |

`XXXX` is the last 4 hex digits of the board's WiFi MAC address (e.g.
`OpenAstro-915D`), applied automatically on first boot so multiple boards in
the same place each get a unique hotspot name.

**Connecting**

- **On the hotspot** (`OpenAstro-XXXX`): `ssh astro@172.24.1.1`. This always
  works: the access point starts automatically at every boot.
- **On your network** (Ethernet or WiFi): `ssh astro@openastro.local`, or the
  IP address your router assigned. `.local` names work on macOS, iOS,
  Windows 10/11 and most Linux desktops.
- **`openastro.lan`** works only if your router registers device names
  (OpenWrt and GL.iNet do; many routers do not).
- **If you change the hostname**, use `<new-name>.local`.

### WiFi: hotspot and your home network

**Can it do both at the same time? Yes.** The hotspot stays on when the
ASIAIR Plus joins your own WiFi network.

- **Join your network** from the WiFi card in AlpacaBridge's web page, or with
  `sudo nmcli dev wifi connect <SSID> password <pass>`.
- **The ASIAIR Plus is then reachable both ways**: `172.24.1.1` on the hotspot, and
  `openastro.local` on your network.
- **Both share one radio, so they also have to share one WiFi channel.** The
  hotspot starts on 2.4 GHz channel 6. If the connection drops, especially on
  a 5 GHz network, join your router's 2.4 GHz network instead or use Ethernet.
- **Ethernet works alongside the hotspot** and is the most reliable choice.

Joining a network with the hotspot on was tested on the Raspberry Pi 3B+, 4
and 5 (2026-08-17). The ASIAIR Plus uses the same WiFi setup, but this test
hasn't been repeated on it.

The hotspot runs on its own virtual interface (`ap0`) and your network on
`wlan0`, both managed by NetworkManager.

## AlpacaBridge

[AlpacaBridge](https://github.com/open-astro/AlpacaBridge) is **preinstalled**
from the OpenAstro apt repository, so the device works at a dark site straight
from the flash - no internet required. When the device does have internet, it
stays current with `sudo apt update && sudo apt upgrade`.

## Build the image yourself

The release image is built from a stock Raspberry Pi OS Lite (arm64) image
plus the AraOS layer. On an **aarch64** host (an arm64 Debian box, or a
Pi itself - it's a native chroot, no emulation):

```bash
# 1. grab the latest Raspberry Pi OS Lite arm64 image
wget https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2026-06-19/2026-06-18-raspios-trixie-arm64-lite.img.xz

# 2. bake in the OpenAstro layer and repack
sudo apt install parted e2fsprogs dosfstools
sudo build/build-openastro-image.sh 2026-06-18-raspios-trixie-arm64-lite.img.xz images/openastro-zwo-asiair-plus-cm4.img.xz
```

- [`build/build-openastro-image.sh`](build/build-openastro-image.sh) - customizes
  the Raspberry Pi OS image in a chroot and produces a compressed, flashable
  `.img.xz`.
- [`openastro/openastro-setup.sh`](openastro/openastro-setup.sh) - the AraOS
  layer (ASIAIR Plus power/USB enablement, WiFi AP, baked-in credentials, ZWO
  udev rule). Idempotent; also runnable directly on a booted ASIAIR Plus.

## Sibling projects

- [araos-touptek-stellavita-cm4](https://github.com/open-astro/araos-touptek-stellavita-cm4)
  - same AraOS layer for the ToupTek StellaVita (Pi CM4).
- [araos-raspberrypi](https://github.com/open-astro/araos-raspberrypi)
  - same AraOS layer for the Raspberry Pi 3B+/4/5.
- [araos-orangepi-4pro-a733](https://github.com/open-astro/araos-orangepi-4pro-a733)
  - same AraOS layer for the Orange Pi 4 Pro (Allwinner A733).

## License

See [LICENSE.md](LICENSE.md).
