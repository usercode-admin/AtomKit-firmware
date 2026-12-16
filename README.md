<div align="center">  <img src="./atom.gif" alt="AtomKit Banner" width="600">AtomKit

One PCB. One Function. Zero Bloat.

Independent ESP-based hardware modules and dedicated firmware.

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/usercode-admin/AtomKit-firmware?style=flat-square&color=blue" alt="License"></a>
    <img src="https://img.shields.io/badge/Platform-ESP-orange?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=flat-square" alt="Language">
    <img src="https://img.shields.io/badge/Hardware-Open%20Source-success?style=flat-square" alt="Hardware">
  </p>  <p>
    <img src="https://img.shields.io/github/stars/usercode-admin/AtomKit-firmware?style=flat-square" alt="Stars">
    <img src="https://img.shields.io/github/last-commit/usercode-admin/AtomKit-firmware?style=flat-square" alt="Last Commit">
  </p></div>---

Overview

AtomKit is a collection of independent, single-purpose hardware modules based on ESP microcontrollers.

Each module is designed as a separate hardware unit, with its own PCB layout, component selection, GPIO allocation, and dedicated firmware.

The project follows a modular approach rather than integrating multiple functions into a single device. Each module is developed independently to keep its hardware and firmware specific to its intended purpose.

This approach helps reduce unnecessary hardware and software complexity, minimize peripheral conflicts, improve resource utilization, and maintain compact physical designs.

AtomKit is an independent hardware project. Its modules are developed around their own requirements and are not based on a specific all-in-one device architecture.

Repository Structure

This repository acts as a central location for the individual AtomKit modules.

A module may contain the following files:

Directory / File| Description
"hardware/"| PCB layouts and hardware design files
"firmware/"| Module-specific C++ source code
"docs/"| Pinouts, wiring diagrams and technical documentation
"gerber/"| Manufacturing output files
"BOM/"| Bill of Materials
"README.md"| Module-specific documentation

Actual directory contents may vary between modules.

Hardware Design

Each module has an independent PCB design based on its functional requirements.

Hardware development considers:

- GPIO allocation and pin availability.
- Peripheral compatibility and resource conflicts.
- PCB dimensions and component placement.
- Power requirements and consumption.
- Signal routing and RF considerations where applicable.
- Interface and connector selection.

The objective is to keep each board as small and straightforward as practical without introducing unnecessary hardware dependencies.

Firmware

Each module has its own firmware implementation, written primarily in C++ for compatible ESP platforms.

Firmware is developed according to the hardware configuration and intended functionality of its corresponding module.

This keeps the codebase focused and avoids carrying unrelated features, drivers, or dependencies between modules.

Development Environment

Depending on the module, development may use:

- PlatformIO
- Arduino IDE
- ESP-IDF

Specific board configurations, libraries, dependencies, and build instructions are documented separately for each module.

Getting Started

Clone the repository:

git clone https://github.com/usercode-admin/AtomKit-firmware.git
cd AtomKit-firmware

Navigate to the module you want to work with.

Review its documentation before compiling or connecting the hardware.

Build and flash the firmware using the development environment specified by that module.

Design Approach

AtomKit follows a few practical design considerations:

- Single-purpose design: Each module is built for a defined function.
- Hardware independence: Each module has its own PCB and component configuration.
- Dedicated firmware: Software is maintained separately for each hardware unit.
- Resource efficiency: Hardware peripherals and GPIOs are allocated according to actual requirements.
- Compact layout: PCB dimensions and component placement are considered during development.

Disclaimer

This repository is intended for educational purposes, electronics development, embedded systems experimentation, and authorized security research.

Users are responsible for ensuring that the hardware and firmware are operated in compliance with applicable laws and regulations, particularly those concerning wireless transmission and security testing.

Contributing

Contributions and technical improvements are welcome.

You can contribute through:

- PCB design improvements.
- Firmware corrections and optimizations.
- Hardware compatibility testing.
- Documentation updates.
- Bug reports and feature suggestions.

Please open an issue or submit a pull request for proposed changes.

License

This project is licensed under the MIT License.

See the "LICENSE" (LICENSE) file for details.

---

<div align="center">AtomKit

Independent hardware. Dedicated firmware.

</div>
