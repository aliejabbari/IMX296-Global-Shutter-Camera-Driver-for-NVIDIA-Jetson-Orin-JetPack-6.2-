# IMX296 Global Shutter Camera Driver for NVIDIA Jetson Orin (JetPack 6.2)

An **out-of-tree, loadable** Linux driver and device-tree overlays that bring the **Sony IMX296**
global-shutter sensor up on NVIDIA Jetson **Orin Nano** and **Orin NX**, validated on two carrier
boards — the **NVIDIA Orin Nano Developer Kit** and the **Seeed Studio reComputer A603** — running
**JetPack 6.2 / L4T 36.4.x** (kernel `5.15.148-tegra`).

No kernel rebuild. No reflash. Install a `.ko` + a device-tree overlay, reboot, stream.

> **Need this working on *your* carrier board or module?** Custom carriers route the CSI lanes to
> different NVCSI bricks and use different reset/clock wiring — the values below are board-specific.
> I port IMX296 (and other sensors) to custom Jetson carriers as a fixed-fee service.
> **Contact: `<Ali Jabbari>` — `<alijabbari.contact@gmail.com>` ·**

---

## Why this exists

On JetPack 6, NVIDIA moved sensor drivers out of the kernel tree, and there is **no in-box IMX296
support**. The options that exist today are heavyweight (full-kernel-patch-and-reflash) or tied to a
single vendor's camera modules. Meanwhile the NVIDIA developer forums are full of people stuck with
"`/dev/video0` not found" on IMX296 + Orin + JetPack 6.x.

This repo is a **practical, loadable-module** path: tegracam-based, works with `nvarguscamerasrc`/Argus
and raw V4L2, tuned for the **monochrome IMX296** at a true **30 fps**, and proven bit-exact on two
different carriers.

## What's validated

| Item | Status |
|---|---|
| Sony IMX296 (mono, `0xca00`) on Orin Nano Devkit (CSI, `serial_b`/port-index 1) | ✅ streaming, Argus + V4L2 |
| Sony IMX296 on Seeed reComputer A603 (W9, `serial_a`/port-index 0) | ✅ streaming, Argus + V4L2 |
| JetPack 6.2 / L4T 36.4.x, kernel 5.15.148-tegra | ✅ |
| True 30.0 fps, exact exposure/gain controls | ✅ |
| Monochrome pipeline (no false color) | ✅ |
| Bit-exact validation via sensor test-pattern golden frame | ✅ |
| On-board 54 MHz oscillator modules (e.g. RPi Global Shutter, Inno-Maker) | ✅ |

> Hardware ceiling note: the A603 exposes a single 15-pin CSI connector wired for ≤2 lanes with no
> external-trigger pin. The devkit exposes its standard dual CSI. Both are 1-lane for IMX296.

## Repository layout

```
driver/
  nv_imx296***.c             
  imx296_mode_****.h       
  Makefile                
device-tree/
  tegra234-camera-imx296-*****.dtsi   # Orin Nano Devkit (serial_b)
  tegra234-camera-imx296-*****.dtsi     # Seeed A603 (serial_a)
docs/
*****
test/
  golden_frame.md          # test_mode=1 bit-exact validation method
```

## The carrier matrix (the heart of a port)

These are the values that change per carrier. **They are not guessable from the datasheet's pin
*names*** — 
*******
*******
*******
.....

## Hire me for custom integration

This repo proves the method on two carriers. **Your** board almost certainly uses different CSI
brick / lane / polarity / I2C wiring. I offer:

- **Fixed-fee bring-up** — your IMX296 (or other sensor) streaming on your Jetson carrier, with Argus.
- **Custom modes** — resolutions, frame rates, external trigger, HDR where the sensor supports it.
- **BSP packaging** — a flashable image or installer for your module + carrier combo.
- **Retainer support** — across JetPack updates and product revisions.

**`<Ali Jabbari>` · `<alijabbari.contact@gmail.com>` ·**

## License

GPLv2 for the kernel driver (`driver/`), as required for Linux kernel modules.
Device-tree sources and documentation: MIT. See [`LICENSE`](LICENSE).
