<div align="center">
  <img src="./0005_13(2).png" alt="AtomKit Banner" width="600" />

  <h1>AtomKit</h1>

  <p><strong>Independent ESP-based hardware modules and dedicated firmware.</strong></p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/usercode-admin/AtomKit-firmware?style=flat-square&color=blue" alt="License" /></a>
    <img src="https://img.shields.io/badge/Platform-ESP-orange?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=flat-square" alt="Language" />
    <img src="https://img.shields.io/badge/Hardware-Open%20Source-success?style=flat-square" alt="Hardware" />
  </p>

  <p>
    <img src="https://img.shields.io/github/stars/usercode-admin/AtomKit-firmware?style=flat-square" alt="Stars" />
    <img src="https://img.shields.io/github/last-commit/usercode-admin/AtomKit-firmware?style=flat-square" alt="Last Commit" />
  </p>
</div>

---

## Table of Contents

- [Overview](#overview)
- [Design Approach](#design-approach)
- [Repository Structure](#repository-structure)
- [Hardware Design](#hardware-design)
- [Firmware](#firmware)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Overview

**AtomKit** is a collection of independent, single-purpose hardware modules based on ESP microcontrollers.

Each module is designed as a separate hardware unit with its own PCB layout, component selection, GPIO allocation, and dedicated firmware. Rather than integrating multiple functions into a single device, AtomKit follows a modular approach—keeping both hardware and software strictly focused on their intended purpose.

This architecture reduces unnecessary complexity, minimizes peripheral conflicts, improves resource utilization, and keeps each physical board compact.

> **Note:** AtomKit is an independent hardware project. Its modules are developed around their own specific requirements and are not based on an all-in-one device architecture.

---

## Design Approach

| Principle | Description |
| :--- | :--- |
| **Single-purpose design** | Each module is built for one clearly defined function. |
| **Hardware independence** | Every module has its own PCB layout and component configuration. |
| **Dedicated firmware** | Software is maintained separately for each hardware unit. |
| **Resource efficiency** | Peripherals and GPIOs are allocated strictly according to actual needs. |
| **Compact layout** | PCB dimensions and component placement are optimized during development. |

---

## Repository Structure

This repository serves as a central hub for individual AtomKit modules. Each module directory typically follows this layout:

```text
module-name/
├── hardware/       # PCB layouts and hardware design files
├── firmware/       # Module-specific C++ source code
├── docs/           # Pinouts, wiring diagrams, and technical documentation
├── gerber/         # Manufacturing output files
├── BOM/            # Bill of Materials
└── README.md       # Module-specific documentation
