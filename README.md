<h1 align="center">Smart A/C Control</h1>
<p align="center"><strong>Smart Evaporative Cooler Controller</strong><br>A local-first IoT retrofit for a conventional two-speed evaporative air cooler.</p>
<p align="center"><a href="#system-architecture">Architecture</a> · <a href="#hardware-design">Hardware</a> · <a href="BOM.md">BOM</a> · <a href="#android-application">Android</a> · <a href="#project-gallery">Gallery</a> · <a href="#project-status">Status</a></p>

**Designed and developed by [Alireza Mojarad](https://mojarad.ir) · 2026**

## Overview

Smart A/C Control is a complete embedded and IoT system that upgrades a conventional evaporative cooler with intelligent temperature-based control, a native Android application, local-network operation and optional cloud access. The design separates decision-making and user interaction from the remote relay controller, connected over a wired RS485 link.

The main objective is straightforward: keep everyday cooling control available on the local network even when the Internet is unavailable, while retaining remote monitoring and control when cloud connectivity is available.

## From Prototype to Custom PCB

The project began as a physical, functional prototype assembled from off-the-shelf electronic modules. The initial controller was built and used before the custom PCB designs were developed. This progression helped establish the system architecture, control logic and practical wiring requirements.

The next hardware iteration introduces two dedicated PCBs: a compact wall-side master controller and a larger cooler-side remote controller. Several components and protection arrangements were updated, and the original perfboard assemblies were redesigned as custom PCBs.

**The prototype photos and video show an earlier physical build, not the latest PCB hardware.** Although the component selection and physical implementation have evolved, the core concept remains unchanged: an ESP32 master, a wired RS485 link, a dedicated Arduino Nano remote controller, and independent pump and two-speed motor control. The published PCB drawings are the latest design revisions; their manufacture, installation and electrical validation are not established by the prototype photos.

## System Architecture

```mermaid
flowchart TD
    A["Android app / Kotlin + Compose"]
    W["Local web dashboard"]
    L["Local REST API / Wi-Fi LAN"]
    C["Cloud backend / HTTPS · PHP · MySQL"]
    M["Master controller / ESP32-C6 SuperMini"]
    S["HTU21D / Temperature + humidity"]
    B["Wall push button + WS2812 status LED"]
    R["Remote controller / Arduino Nano"]
    D["ULN2003 + relay outputs"]
    P["Water pump"]
    Lo["LOW speed"]
    Hi["HIGH speed"]
    A --> L
    W --> L
    A --> C
    L --> M
    C <--> M
    S --> M
    B <--> M
    M <-->|"RS485 / MAX485 · 9600 bps"| R
    R --> D
    D --> P
    D --> Lo
    D --> Hi
```

| Layer | Technology | Responsibility |
|---|---|---|
| Master | ESP32-C6 SuperMini | Automation, network connectivity, user inputs, sensing and control decisions |
| Remote | Arduino Nano / ATmega328P | Local relay execution, output sequencing and communication fail-safe |
| Field link | UART via MAX485 RS485 | Wired controller-to-controller commands and status |
| Mobile | Kotlin, Jetpack Compose | Monitoring, manual control, schedules, charts and settings |
| Local interface | REST API / Wi-Fi LAN | Direct control independently of Internet access |
| Cloud | HTTPS, PHP, MySQL | Remote control and historical data |

## Control and Automation

| Capability | Description |
|---|---|
| Manual control | On/off, pump-managed start and LOW/HIGH motor control |
| Temperature automation | Target temperature, start differential and minimum on/off durations |
| Timer | Selectable timed cooling operation |
| One-time scheduling | Controller-authoritative start and optional stop time; no daily repetition |
| Winter mode | Disables normal cooling while retaining monitoring and maintenance logic |
| Periodic maintenance | Monthly maintenance routine designed to help maintain the cooler during the off-season |
| Child lock | Limits accidental operation through the wall switch |
| Local and cloud operation | Direct local access with optional Internet-based remote control |
| History and charts | Temperature, humidity, cooling time and bounded event diagnostics |
| OTA | Authenticated ESP32 firmware update mechanism |

The latest firmware and Android development builds include one-time scheduling, sender attribution and finer temperature-target adjustment. End-to-end compatibility and physical validation remain required before describing these additions as production-verified.

### Control safety logic

The firmware is designed around explicit operating states and safety-oriented transitions, including:

- A 60-second pump pre-wet sequence before normal motor start.
- LOW/HIGH output mutual exclusion.
- A 1.5-second speed-change dead time.
- Remote-side communication timeout and fail-safe shutoff.
- Boot-safe OFF and rejection of obsolete cloud commands in the newer firmware.

These are software design measures, not a substitute for electrical protection, correctly rated hardware, installation review or independent verification.

## Hardware Design

| | Master / lower controller | Remote / upper controller |
|---|---|---|
| **Latest design revision** | Rev05 | Rev07 |
| **Board dimensions** | 60 × 60 mm | 180 × 100 mm |
| **MCU** | ESP32-C6 SuperMini | Arduino Nano V3.0 |
| **Main modules** | HTU21D, MAX485, WS2812, HLK-PM01 | MAX485, ULN2003, 12 V T91 relays, separate 12 V and 5 V supplies |
| **PCB routing** | Two layers | Bottom copper only |
| **Schematic PDF** | [Master Rev05 schematic](hardware/master/SmartAC_Master_Rev05_Schematic.pdf) | [Remote Rev07 schematic](hardware/remote/SmartAC_Remote_Rev07_Schematic.pdf) |
| **PCB PDF** | [Master Rev05 PCB](hardware/master/SmartAC_Master_Rev05_PCB.pdf) | [Remote Rev07 PCB](hardware/remote/SmartAC_Remote_Rev07_PCB.pdf) |

The PCB documents include component-side and copper-layer reference views and actual-size mechanical checking pages. See the [hardware notes](hardware/README.md) for design status and limitations.

The [Bill of Materials (BOM)](BOM.md) documents the costed hardware estimate in USD. The priced-item subtotal is **$28.15**; PCB manufacturing, unpriced items, assembly, shipping and software are excluded. The estimate references the preceding Rev04/Rev06 component list, while the latest published drawings are Rev05/Rev07.

## Android Application

The native Android application provides a consumer-facing interface with a dedicated engineering diagnostics area. It supports local and cloud control, live environmental measurements, manual and automatic operation, timers and historical charts.

<p align="center"><a href="media/android/control.jpg"><img src="media/android/control.jpg" alt="Smart A/C Android manual control screen" width="320"></a></p>
<p align="center"><strong>Manual control — native Jetpack Compose interface</strong></p>

| Screen | Full screenshot |
|---|---|
| Home dashboard | [View Home](media/android/home.jpg) |
| Manual control | [View Control](media/android/control.jpg) |
| Automation, timer and settings | [View Automation](media/android/automation.jpg) |

### Download Android APK

[**Download Smart A/C v1.0.12 (APK)**](https://github.com/drwilly69/SmartAC/raw/refs/heads/main/android/SmartAC_v1.0.12-release.apk) · [SHA-256 checksum](android/SmartAC_v1.0.12-release.apk.sha256)

| Build details | Value |
|---|---|
| Application | Smart A/C Control |
| Version | 1.0.12 (version code 12) |
| Android | 8.0 (API 26) or newer |
| File size | 2.75 MB |
| Package | `com.mojarad.smartac` |
| Build | Signed release APK; CI build, tests and signature verification passed |

This is a signed development-baseline build, provided for project demonstration and compatible Smart A/C installations. The app includes the author's default connection settings; access to cloud control requires valid credentials. A compatible controller is needed for live operation. The published APK does not include the Android source code.

## Project Gallery

The photographs document the first functional, module-based implementation from component selection and perfboard assembly through bench testing and enclosure integration. These are historical development images; the newer PCB designs retain the same fundamental operating principle with updated components and layout.

| Original master controller | Original remote relay controller |
|:---:|:---:|
| <a href="media/prototype/06-master-controller-power-supply.jpg"><img src="media/prototype/06-master-controller-power-supply.jpg" alt="Original master controller on perfboard" width="300"></a> | <a href="media/prototype/08-remote-enclosure-wiring-view-1.jpg"><img src="media/prototype/08-remote-enclosure-wiring-view-1.jpg" alt="Original remote controller installed inside an enclosure" width="300"></a> |

- [Browse all 10 prototype photographs with captions](media/prototype/README.md)
- [Watch the breathing status LED demonstration](media/videos/ready-status-led-breathing.mp4)
- [Android application screenshots](media/android/)

### Breathing status LED

The WS2812 status indicator was designed to gently brighten and dim in a breathing animation. The short video captures this intentional visual effect on the original prototype, rather than a complete demonstration of the cooler's functions.

## Repository Layout

```text
SmartAC/
├── README.md
├── BOM.md                  # Costed component list (USD)
├── android/                 # Signed APK and SHA-256 checksum
├── hardware/
│   ├── README.md
│   ├── master/             # Master Rev05 schematic and PCB PDFs
│   └── remote/             # Remote Rev07 schematic and PCB PDFs
└── media/
    ├── android/            # Application screenshots
    ├── prototype/          # Original prototype photos
    └── videos/             # Demonstrations
```

## Project Status

| Deliverable | Status |
|---|---|
| Physical module-based prototype | Built; 10 photographs and LED demonstration published |
| Master PCB design | Rev05 documented |
| Remote PCB design | Rev07 documented |
| New PCB fabrication and electrical validation | Not yet documented |
| ESP32 firmware | v2.7.0 development baseline |
| Android app | v1.0.12 baseline; newer integration changes pending validation |
| Latest public APK | v1.0.12 — [Download APK](https://github.com/drwilly69/SmartAC/raw/refs/heads/main/android/SmartAC_v1.0.12-release.apk) |
| Costed BOM | Published — previous revision estimate; latest protection details require reconciliation |

## Important Notes

This repository is a public engineering portfolio and documentation reference. Firmware, Android source, backend code, native CAD project files and production fabrication files are not included.

The system involves mains-voltage equipment. The published documents are for technical reference and mechanical review, **not fabrication or installation instructions**. The new PCB designs require appropriate engineering review and physical verification before use. No safety certification or suitability for a particular installation is claimed.

## Author

**Alireza Mojarad**  
Designed and developed in 2026.  
Website: [mojarad.ir](https://mojarad.ir)

© 2026 Alireza Mojarad. All rights reserved. No open-source license is granted by this documentation repository.
