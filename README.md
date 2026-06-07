# IMX296 Global Shutter Camera Driver for NVIDIA Jetson Orin (JetPack 6.2)

An **out-of-tree, loadable** Linux driver and device-tree overlays that bring the **Sony IMX296**
global-shutter sensor up on NVIDIA Jetson **Orin Nano** and **Orin NX**, validated on the **NVIDIA Orin Nano Developer Kit** running **JetPack 6.2 / L4T 36.4.x** (kernel `5.15.148-tegra`).

No kernel rebuild. No reflash. Install a `.ko` + a device-tree overlay, reboot, stream.

> **Need this working on your custom carrier board?** I can port IMX296 (and other image sensors) to custom Jetson carrier boards. CSI routing, NVCSI brick assignment, GPIO reset lines, clocks, regulators, and I²C topology are carrier-specific and require board-level integration.
>
> **Custom carrier support available.**
>
> **Contact: `<Ali Jabbari>` — `<alijabbari.contact@gmail.com>`**

---

## What's validated

| Item                                                                            | Status                    |
| ------------------------------------------------------------------------------- | ------------------------- |
| Sony IMX296 (mono, `0xca00`) on Orin Nano Devkit (CSI, `serial_b`/port-index 1) | ✅ streaming, Argus + V4L2 |
| JetPack 6.2 / L4T 36.4.x, kernel 5.15.148-tegra                                 | ✅                         |
| True 30.0 fps, exact exposure/gain controls                                     | ✅                         |
| Monochrome pipeline (no false color)                                            | ✅                         |
| Bit-exact validation via sensor test-pattern golden frame                       | ✅                         |
| On-board 54 MHz oscillator modules (e.g. RPi Global Shutter, Inno-Maker)        | ✅                         |

> The repository includes a reference implementation for the NVIDIA Orin Nano Developer Kit. Support for additional carrier boards can be provided through custom integration.

---

## The carrier matrix (the heart of a port)

These are the values that change per carrier. **They are not guessable from the datasheet's pin names.**

Every carrier board can use different:

* CSI connector wiring
* NVCSI brick assignment
* Port index mapping
* I²C bus topology
* Reset GPIOs
* Clock sources
* Power regulators
* Lane polarity configuration

Because of this, device-tree values are board-specific and must be adapted for each carrier.

---

## Custom Carrier Board Support

I can provide IMX296 integration for **custom Jetson carrier boards**, including:

* Fixed-fee sensor bring-up
* Argus and V4L2 support
* Custom resolutions and frame rates
* External trigger integration
* Multi-camera systems
* BSP packaging and deployment
* JetPack migration support
* Support for additional Sony and third-party image sensors

**If your carrier board is not listed in this repository, I can still make IMX296 work on it.**

**`<Ali Jabbari>` · `<alijabbari.contact@gmail.com>`**
