<div align="center">
<img src="./assets/banner_update.png" alt="AtomKit Banner" width="100%" />

# AtomKit

**Independent ESP-based hardware modules and dedicated firmware.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C.svg?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C.svg?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Hardware](https://img.shields.io/badge/Hardware-Custom%20PCB-2E7D32.svg)](#hardware--firmware-layout)
[![Stars](https://img.shields.io/github/stars/usercode-admin/AtomKit-firmware?style=social)](https://github.com/usercode-admin/AtomKit-firmware/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/usercode-admin/AtomKit-firmware)](https://github.com/usercode-admin/AtomKit-firmware/commits/main)

[Overview](#overview) •
[Modules](#modules) •
[Repository Structure](#repository-structure) •
[Getting Started](#getting-started) •
[Releases](#precompiled-firmware--releases) •
[Disclaimer](#disclaimer)

</div>

---

## Overview

**AtomKit** is a collection of independent, single-purpose hardware modules and standalone firmware built around ESP microcontrollers.

Instead of combining multiple radios and peripherals onto one bloated board, each module is engineered as a standalone unit with its own **custom PCB layout**, **component selection**, **GPIO allocation**, and **dedicated firmware**. This modular architecture reduces routing complexity, prevents peripheral conflicts, optimizes power/resource usage, and keeps every board compact.

> **Note:** AtomKit is an independent hardware project. Each module is designed around its own electrical and mechanical constraints rather than an all-in-one device architecture.

---

## Design Approach

| Principle | Description |
| :--- | :--- |
| **Single-purpose design** | Each module is built for one clearly defined RF/hardware function. |
| **Hardware independence** | Every module has its own schematic, PCB layout, and BOM. |
| **Dedicated firmware** | Firmware is maintained independently per hardware unit. |
| **Resource efficiency** | Peripherals and GPIOs are allocated strictly to actual needs. |
| **Compact layout** | Board dimensions, grounding, and placement are optimized for small form factors. |

---

## Modules

### Hardware & PCB Modules (`BoardPCB_module_*`)

| Module | Directory | Target Function | Status |
| :--- | :--- | :--- | :--- |
| **IR Module** | [`BoardPCB_module_IR/`](./BoardPCB_module_IR) | Infrared (IR) TX/RX operations | `In Development` |
| **RF Module** | [`BoardPCB_module_RF/`](./BoardPCB_module_RF) | Sub-GHz RF communication | `In Development` |
| **RFID Module** | [`BoardPCB_module_RFID/`](./BoardPCB_module_RFID) | RFID / NFC reading & emulation | `In Development` |
| **nRF Module** | [`BoardPCB_module_nRF/`](./BoardPCB_module_nRF) | 2.4 GHz transceiver (nRF24L01+) | `In Development` |

### Standalone Firmware Modules (`Module_*`)

| Module | Directory | Target Function | Status |
| :--- | :--- | :--- | :--- |
| **BadBLE** | [`Module_BadBLE/`](./Module_BadBLE) | Bluetooth Low Energy (BLE) HID payload emulation | `In Development` |
| **BadUSB** | [`Module_BadUSB/`](./Module_BadUSB) | USB HID payload emulation | `In Development` |
| **BeaconFlood** | [`Module_BeaconFlood/`](./Module_BeaconFlood) | Wi-Fi Beacon flooding with web server interface | `In Development` |
| **Deauth** | [`Module_Deauth/`](./Module_Deauth) | Wi-Fi deauthentication testing (includes `For_ESP-C5`) | `In Development` |
| **Evil Portal** | [`Module_Evil-Portal/`](./Module_Evil-Portal) | Captive portal testing with OLED support (`evilportal_oled.ino`) | `In Development` |

---

## Repository Structure

```text
AtomKit-firmware/
├── assets/                     # Banners, diagrams, and documentation images
├── community/                  # Community contributions, configs, and shared resources
├── BoardPCB_module_IR/         # Infrared (IR) PCB module
├── BoardPCB_module_RF/         # Sub-GHz RF PCB module
├── BoardPCB_module_RFID/       # RFID / NFC PCB module
├── BoardPCB_module_nRF/        # 2.4 GHz nRF24L01+ PCB module
│   ├── pcb/                    # Schematics, PCB layout, Gerber & BOM
│   └── src/                    # Dedicated C++ firmware source code
├── Module_BadBLE/              # Standalone BLE HID module
├── Module_BadUSB/              # Standalone USB HID module
├── Module_BeaconFlood/         # Wi-Fi Beacon Flood module with web server
├── Module_Deauth/              # Wi-Fi Deauth module (includes For_ESP-C5)
├── Module_Evil-Portal/         # Captive Portal module (evilportal_oled.ino)
├── .gitignore
├── LICENSE
└── README.md

```

---

## Hardware & Firmware Layout

Hardware PCB modules (`BoardPCB_module_*`) are organized into two core directories:

* **`pcb/`** — Hardware design files, schematics, PCB layout, fabrication outputs (Gerber/Drill), and BOM.
* **`src/`** — Dedicated C++ firmware source code tailored to the module's exact GPIO allocation and peripherals.

---

## Precompiled Firmware & Releases

Ready-to-flash `.bin` binaries are distributed via **[GitHub Releases](https://github.com/usercode-admin/AtomKit-firmware/releases)** instead of being tracked directly inside individual module directories.

---

## Getting Started

1. **Clone the repository:**
```bash
git clone [https://github.com/usercode-admin/AtomKit-firmware.git](https://github.com/usercode-admin/AtomKit-firmware.git)
cd AtomKit-firmware

```


2. **Choose a module:**
Navigate into a PCB module (`BoardPCB_module_*/`) to inspect its `pcb/` and `src/` contents, or pick a standalone firmware folder (`Module_*/`).
3. **Build or Flash:**
* **From source (`src/` or `.ino`):** Open in **Arduino IDE** or **PlatformIO**, select your target ESP board and serial port, then compile and flash.
* **Precompiled binaries:** Download the ready-to-use `.bin` files from **[Releases](https://github.com/usercode-admin/AtomKit-firmware/releases)** and flash using `esptool` or your preferred web flasher.



---

## Roadmap

* [ ] Finalize schematics, Gerbers, and BOM for `BoardPCB_module_IR`, `RF`, `RFID`, and `nRF`
* [ ] Add pinout diagrams and wiring guides per module
* [ ] Standardize build & flashing scripts (PowerShell / PlatformIO)
* [ ] Expand `For_ESP-C5` support across wireless testing modules

---

## Contributing

Contributions, hardware review feedback, and pull requests are welcome:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feat/module-update`).
3. Commit your changes (`git commit -m "Update BoardPCB_module_nRF layout"`).
4. Push to the branch (`git push origin feat/module-update`).
5. Open a Pull Request.

Community-submitted resources and configs can also be placed inside the `community/` directory.

---

## Disclaimer

This project is intended strictly for **educational purposes, hardware prototyping, and authorized security/RF research**. Users are solely responsible for complying with all local laws and radio frequency regulations when building, testing, or operating any module from this repository.

---

## License

Distributed under the **MIT License**. See the `LICENSE` file for details.

```text
MIT License

Copyright (c) 2026 user

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

```
