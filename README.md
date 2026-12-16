<div align="center">
  <img src="./atom.gif" alt="AtomKit Banner" width="600" />

  <h1>AtomKit</h1>
  <p><strong>One PCB. One Function. Zero Bloat.</strong></p>
  <p>A collection of standalone, single-purpose ESP-based hardware kits and dedicated firmwares.</p>

  <!-- Badges -->
  <p>
    <a href="https://opensource.org">
      <img src="https://shields.io" alt="License: MIT" />
    </a>
    <img src="https://shields.io" alt="Platform: ESP" />
    <img src="https://shields.io" alt="Language: C++" />
    <img src="https://shields.io" alt="Hardware: Open Source" />
  </p>
</div>

---

## 📖 Overview

**AtomKit** is an open-source hardware and firmware ecosystem designed for security researchers, pentesters, and hardware enthusiasts. 

Instead of cramming multiple protocols into a single, bulky all-in-one device, **AtomKit** takes a strictly modular, single-purpose approach. Each module in this repository is built around its own dedicated PCB layout and tailored C++ firmware—ensuring maximum RF performance, compact form factors, and zero pin conflicts.

## 📦 What's Inside

This central repository aggregates all hardware designs and source codes across the AtomKit ecosystem. Each module directory contains:

*   **Hardware Design:** Schematics, PCB layouts, Gerber files, and Bill of Materials (BOM).
*   **Firmware:** Lightweight, standalone C++ source code optimized for ESP microcontrollers.
*   **Documentation:** Pinouts, wiring guides, and flashing instructions specific to that module.

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd AtomKit
   ```
2. **Navigate to a specific module** folder to access its PCB files and firmware source code.
3. **Compile & Flash** using PlatformIO or Arduino IDE according to the module's individual instructions.

## ⚠️ Disclaimer

All hardware designs and firmwares provided in this repository are strictly for **educational purposes, authorized security auditing, and research**. The authors and contributors are not responsible for any misuse or damage caused by these tools. Always comply with your local laws and regulations regarding radio frequency transmission and security testing.

## 🤝 Contributing

Contributions, hardware revisions, and firmware optimizations are welcome! Feel free to open an issue or submit a pull request.

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
