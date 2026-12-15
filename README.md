## Hi, I'm Alex (`AltursSimracer`) — Linux Sim-Racing Open-Source Ecosystem

I'm a 56-year-old simracer who loves PC gaming and sim-racing on Linux. My current rig: PXN VD10 Direct Drive wheelbase, GT-ONE wheel, Thrustmaster Sim Pedals, and PXN-CB1 button box.

Instead of fighting with Wine wrappers and heavy Windows tools, I build fast, native C++20 & Dear ImGui open-source software for Linux simracers and developers.

---

## The OpenSimWheel Suite (4 Open-Source Projects)

| Project | Description | Target |
| :--- | :--- | :--- |
| [**OpenSimWheel Hub**](https://github.com/AltursSimracer/OpenSimWheel-Linux-Bridge-) | Native C++20 universal telemetry bridge & Web Dash Studio (42 widgets, shift flash, native QR code) for LMU, ACC, AC, ACE, rF2, AMS2, RRRE, PMR. | Linux & Windows Simracers |
| [**OpenSimWheel FFB Control**](https://github.com/AltursSimracer/OpenSimWheel-FFB-Control) | Native C++20 Force Feedback, rotation range (`180°–1440°`), Direct Drive filters, auto-calibrating soft centering, per-sim auto-switch & 96-button live monitor. | Linux Direct Drive Users |
| [**`osw-udev-rules`**](https://github.com/AltursSimracer/osw-udev-rules) | 1-click universal `udev` permission & `hid-universal-pidff` auto-binding rules for PXN, Moza, Simagic, Cammus, Thrustmaster, Logitech, Fanatec & Arduino. | All Linux Simracers |
| [**`osw-telemetry-cpp`**](https://github.com/AltursSimracer/osw-telemetry-cpp) | Zero-dependency single-header (`osw_telemetry.hpp`) C++17/20 SDK to read live telemetry & detect running Linux simulators via `/proc`. | C++ Linux Developers |
| [**`osw-telemetry-cpp`**](https://github.comosw-telemetry-cpp) | Zero-dependency single-header (`osw_telemetry.hpp`) C++17/20 SDK to read live telemetry & detect running Linux simulators via `/proc`. | C++ Linux Developers |

---

## Quick Guide: Sim-Racing on Linux Without Headaches / Guida Rapida Sim-Racing su Linux

### 1. Unlock USB Permissions for Wheels, Pedals & Button Boxes (1-Click)
Linux blocks non-root write access to `/dev/input/event*` and `/dev/hidraw*` by default, which disables Force Feedback. Install the universal rules once:
```bash
git clone https://github.comosw-udev-rules.git
cd osw-udev-rules && ./install.sh
```

### 2. Verify Direct Drive Force Feedback (`hid-universal-pidff`)
Modern Linux kernels (`6.12+`, or `universal-pidff` DKMS on older kernels) support Direct Drive wheelbases natively:
```bash
lsmod | grep pidff
```
Then launch **OpenSimWheel FFB Control** to verify steering angle, Force Feedback gain, and rotation range (`540°` for GT3/LMP2, `360°` for Formula, `900°` for road/drift).

### 3. Best Steam / Proton Settings for Sim-Racing
- Use **Proton Experimental** or **GE-Proton** in Steam (*Properties → Compatibility*).
- Disable **Steam Input** per game (*Properties → Controller → Disable Steam Input*) so simulators talk directly to your wheel and pedals via `evdev` without virtual gamepad interference.
- Run **OpenSimWheel Hub** alongside your simulator to stream live telemetry to any tablet, phone, or secondary screen over your local Wi-Fi.

---

## Support the Projects / Supporta i Progetti

All projects are 100% free and open source (**GPL-3.0**). If they help you enjoy sim-racing on Linux, any coffee is appreciated!

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/alturs)
[![PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.me/Alturs329)
