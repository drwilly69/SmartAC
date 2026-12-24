# Bill of Materials (BOM)

**Project:** Smart A/C Control  
**Cost estimate reference:** Master Rev04 / Remote Rev06  
**Latest hardware drawings:** Master Rev05 / Remote Rev07  
**Designed and developed by:** Alireza Mojarad  
**Currency:** USD

This costed component list represents the supplied procurement estimate for the preceding design revisions. The newer PCB designs retain the same core system architecture but include component and protection updates. See the [latest hardware documentation](hardware/README.md) for the current drawings.

| Item | Description | Qty | Unit Price (USD) | Total (USD) |
|------|-------------|----:|-----------------:|------------:|
| ESP32-C6 SuperMini | Master controller | 1 | 3.61 | 3.61 |
| HLK-PM01 | Isolated AC-DC 5V power supply | 1 | 2.34 | 2.34 |
| HTU21D | Temperature & humidity sensor | 1 | 0.93 | 0.93 |
| MAX485 RS485 Module | UART to RS485 transceiver | 2 | 0.34 | 0.68 |
| Deland Asa Doorbell Push Button | Wall-mounted momentary push button | 1 | 0.83 | 0.83 |
| WS2812 RGB LED Module | Addressable status LED | 1 | 0.17 | 0.17 |
| Arduino Nano V3.0 | ATmega328P remote controller | 1 | 3.10 | 3.10 |
| ULN2003 Driver Module | Relay coil driver | 1 | 0.49 | 0.49 |
| JQX-4501F-1C-S (T91) Relay | 12V 30A power relay | 3 | 0.80 | 2.40 |
| Hi-Link HLK-5M12 | Isolated AC-DC 12V 420mA power supply | 1 | 2.50 | 2.50 |
| Hi-Link HLK-5M05 | Isolated AC-DC 5V 1A power supply | 1 | 2.50 | 2.50 |
| Fuse Holder + T1A Fuse | PCB-mounted 5×20mm 250VAC fuse | 1 | 0.50 | 0.50 |
| 20D561K MOV | Proposed 350VAC 20mm surge protection varistor | 1 | 0.05 | 0.05 |
| Thermal Cutoff | Separate MOV thermal protection | 1 | TBD | TBD |
| TMOV14RP320E | Thermally protected MOV for master board (preceding revision) | 1 | TBD | TBD |
| 1N4007 | Relay flyback diode | 3 | 0.02 | 0.06 |
| 10kΩ Resistor | Axial resistor | 2 | 0.002 | 0.004 |
| 20kΩ Resistor | Axial resistor | 1 | 0.005 | 0.005 |
| 2-Pin Screw Terminal | 7.62mm pitch | 3 | TBD | TBD |
| 2-Pin Screw Terminal | 5.08mm pitch | 2 | TBD | TBD |
| 3-Pin Screw Terminal | 5.08mm pitch | 1 | TBD | TBD |
| 4-Pin Screw Terminal | 5.08mm pitch | 1 | TBD | TBD |
| Custom Master PCB | 60×60mm, double-sided | 1 | TBD | TBD |
| Custom Remote PCB | 180×100mm, single-sided routing | 1 | TBD | TBD |
| 4×1.5mm² Solid Copper Cable | Power and RS485 wiring | 2 m | 0.93/m | 1.86 |
| Weatherproof Enclosure | Target size 200×120×75mm | 1 | 5.67 | 5.67 |
| Female Crimp Terminals | Cooler and relay wiring terminals | 15 | 0.03 | 0.45 |
| Master Wall Box | Wall-mounted enclosure | 1 | TBD | TBD |
| Pin Headers | Module mounting headers | As required | TBD | TBD |
| M3 Mounting Hardware | PCB mounting screws and standoffs | 4 | TBD | TBD |
| Insulation & Cable Glands | Electrical insulation and strain relief | As required | TBD | TBD |
| Master External Input Protection | Appropriately rated equipment protection | 1 | TBD | TBD |
| | | | **Estimated Hardware Subtotal (priced items only)** | **$28.15** |

## Notes

- All prices are expressed in US dollars (USD).
- Prices represent actual purchases and selected component estimates.
- TBD indicates pricing that has not yet been determined.
- The subtotal is the sum of the displayed priced rows, rounded to the nearest cent.
- PCB manufacturing, unpriced components, shipping, and assembly costs are excluded from the estimated subtotal.
- Software development, firmware, Android application, backend infrastructure, and cloud hosting are excluded.
- Electrical protection components and mains-voltage hardware require professional safety review and validation.
- The 20D561K MOV remains a proposed component pending validation.

### Hardware revision note

The publicly documented Master Rev05 and Remote Rev07 drawings show separate MOV thermal-cutoff protection on both controller designs. The earlier BOM retains the preceding master MOV entry and quantities; the latest protection components and quantities have not been independently re-costed. This document is a budget reference rather than a procurement, fabrication or electrical-safety release.

---

Designed and developed by **Alireza Mojarad**

Website: [mojarad.ir](https://mojarad.ir)
