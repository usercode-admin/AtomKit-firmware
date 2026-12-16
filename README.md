<div align="center">
  <img src="./atom.gif" alt="AtomKit Banner" width="600">  <h1>AtomKit</h1>
  <p><strong>One PCB. One Function. Zero Bloat.</strong></p>
  <p>A collection of standalone, single-purpose ESP-based hardware kits and dedicated firmwares.</p>  <p>
    <a href="LICENSE">
      <img src="https://img.shields.io/github/license/usercode-admin/AtomKit-firmware?style=flat-square&color=blue" alt="MIT License">
    </a>
    <img src="https://img.shields.io/badge/Platform-ESP32-orange?style=flat-square" alt="Platform ESP32">
    <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=flat-square" alt="Language C++">
    <img src="https://img.shields.io/badge/Hardware-Open%20Source-success?style=flat-square" alt="Open Source Hardware">
  </p>  <p>
    <img src="https://img.shields.io/github/stars/usercode-admin/AtomKit-firmware?style=flat-square" alt="GitHub Stars">
    <img src="https://img.shields.io/github/forks/usercode-admin/AtomKit-firmware?style=flat-square" alt="GitHub Forks">
    <img src="https://img.shields.io/github/last-commit/usercode-admin/AtomKit-firmware?style=flat-square" alt="Last Commit">
  </p>
</div>---

📖 Overview

AtomKit is an open-source hardware and firmware ecosystem designed for security researchers, penetration testers, electronics enthusiasts, and hardware developers.

Instead of combining multiple protocols into a single, bulky all-in-one device, AtomKit follows a strictly modular, single-purpose architecture.

Each module features its own dedicated PCB design and tailored C++ firmware, ensuring optimized RF performance, compact form factors, hardware isolation, and minimal pin conflicts.

📦 What's Inside

This repository serves as the central hub for hardware designs and firmware across the AtomKit ecosystem.

Each module directory may contain:

- Hardware Design: Schematics, PCB layouts, Gerber files, and Bill of Materials (BOM).
- Firmware: Lightweight, standalone C++ source code optimized for ESP microcontrollers.
- Documentation: Pinouts, wiring diagrams, configuration guides, and flashing instructions.
- Development Files: PlatformIO configurations, Arduino IDE projects, and supporting resources.

🚀 Getting Started

1. Clone the Repository

git clone https://github.com/usercode-admin/AtomKit-firmware.git
cd AtomKit-firmware

2. Explore Modules

Navigate to the desired module directory to access its hardware designs, firmware, and documentation.

3. Build & Flash

Depending on the module, firmware can be compiled and flashed using:

- PlatformIO
- Arduino IDE
- ESP-IDF

Refer to the individual module documentation for specific build configurations and flashing instructions.

🧩 Design Philosophy

AtomKit is built around four core principles:

- Modularity: Each device serves a dedicated purpose.
- Efficiency: Optimized firmware and compact PCB layouts.
- Isolation: Independent hardware designs minimize peripheral and GPIO conflicts.
- Openness: Hardware designs and firmware are available for community development.

⚠️ Disclaimer

All hardware designs and firmware provided in this repository are intended for educational purposes, authorized security auditing, electronics experimentation, and research.

Users are responsible for ensuring that their activities comply with applicable laws and regulations, particularly those concerning radio frequency transmission and cybersecurity.

The authors and contributors are not responsible for misuse or damage resulting from these projects.

🤝 Contributing

Contributions, hardware revisions, bug reports, and firmware optimizations are welcome.

Feel free to:

- Open an issue to report bugs or suggest improvements.
- Submit a pull request with your changes.
- Share hardware revisions and documentation.

📄 License

This project is licensed under the MIT License.

See the "LICENSE" (LICENSE) file for details.
