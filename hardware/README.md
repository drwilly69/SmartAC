# Hardware design references

The two controllers were designed to replace the module-based layout of the original physical prototype. These are the latest documented PCB design revisions, not evidence of manufacture or completed certification.

| Board | Schematic | PCB reference |
|---|---|---|
| Master Rev05 (60 × 60 mm, two-layer routing) | [Schematic](master/SmartAC_Master_Rev05_Schematic.pdf) | [PCB](master/SmartAC_Master_Rev05_PCB.pdf) |
| Remote Rev07 (180 × 100 mm, bottom copper only) | [Schematic](remote/SmartAC_Remote_Rev07_Schematic.pdf) | [PCB](remote/SmartAC_Remote_Rev07_PCB.pdf) |

## Master / wall-side controller
The ESP32-C6 SuperMini manages sensing, automation, local and cloud communication, the wall-mounted button and the status LED. The board incorporates an HLK-PM01 supply and a MAX485 interface.

## Remote / cooler-side controller
The Arduino Nano controls the pump and two motor-speed outputs through a ULN2003 driver and three relay coils. The Rev07 layout includes separate 5 V and 12 V supplies. As indicated in the supplied drawings, the power-contact connections are off-board rather than routed on the PCB copper.

## Document limitations
The PDFs contain reference views and mechanical-checking pages, not Gerber manufacturing files. The documents record CAD checks; these do not establish electrical safety, motor-load suitability or regulatory compliance. Verify the actual modules, enclosure, external wiring and protection in a qualified design review before fabrication or installation.

The [costed BOM](../BOM.md) is provided as a budget reference for the preceding Rev04/Rev06 component list. The latest PCB revisions include updated components and protection arrangements; their quantities and pricing require reconciliation. The original prototype is documented in the [photo gallery](../media/prototype/README.md).
