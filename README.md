# OmniCore-SDR-Hardware

**English** · [简体中文](README.zh-CN.md)

> **Warning: do not transmit without a license.** This open-source project is for learning and research only. Do not use this device to transmit radio signals unless you hold the license required by law. Follow the radio regulations where you are, and do not interfere with licensed radio services.

OmniCore SDR is a software-defined radio transceiver built on **AD9361 + Zynq-7020 + CH32H417**. The 8-layer board carries two receive and two transmit RF chains, high-speed USB 3.0, Gigabit Ethernet, an external reference clock input, and a separate USB debug port.

This repository holds the hardware design sources and the enclosure files: the Altium Designer project, schematics, PCB, and integrated component library, plus enclosure models and manufacturing drawings for **CNC aluminum**, **dual-layer acrylic**, and **FDM 3D-printed** options. Firmware, the board-side Linux, and the host software live in their own repositories.

<p align="center">
  <img src="docs/images/omnicore-sdr-overview.webp" alt="OmniCore SDR project overview" width="720" />
</p>

## Contents

- [Hardware overview](#hardware-overview)
- [Hardware architecture](#hardware-architecture)
- [Project and schematic files](#design-files)
- [PCB fabrication](#pcb)
- [Enclosures and 3D models](#enclosures)
- [Hardware photos](#hardware-photos)
- [Related repositories](#related-projects)
- [License](#license)

<a id="hardware-overview"></a>

## Hardware overview

OmniCore SDR is designed around high-speed IQ transfer, compatibility with the ADI software ecosystem, and flexible clocking. USB 3.0 connects to the OmniCore host software; Gigabit Ethernet, together with the board-side Linux, exposes a libiio interface for tools such as GNU Radio, IIO Oscilloscope, and pyadi-iio.

<p align="center">
  <img src="docs/images/pcb-top-view.png" alt="3D top view of the OmniCore SDR main board; the RF connectors on the right are, from top to bottom, TX1, RX1, RX2, TX2" width="960" />
</p>

| Item | Configuration and notes |
| --- | --- |
| RF transceiver | AD9361, 2 receive and 2 transmit channels |
| Sample rate | Up to 61.44 MSPS per channel as configured on the AD9361; usable throughput depends on the channel combination, data format, and firmware |
| Processor | Zynq-7020 (XC7Z020-2CLG400I); the PL handles high-speed data, the PS handles system and board control |
| USB bridge | CH32H417, USB 3.0, 5 Gbit/s nominal link rate |
| Memory | Two MT41K256M16 DDR3L, 32-bit bus, 1 GiB total |
| Boot and storage | QSPI flash, SD card |
| Network | RTL8211FD Gigabit Ethernet PHY + RJ45 |
| Debug | FT2232H on a separate USB port, providing JTAG / UART |
| Reference clock | 40 MHz on board; external 10 MHz reference input |
| Sync and LO | PPS input; separate external LO inputs for RX and TX |
| Board peripherals | Temperature monitoring, fan header, button, and RGB status LEDs |
| PCB | 8-layer FR4, 1.6 mm finished thickness |

61.44 MSPS is the per-channel sample rate, not the usable RF bandwidth. If another AD936x part is fitted, the channel count, frequency range, and bandwidth follow that part.

<a id="hardware-architecture"></a>

## Hardware architecture

<p align="center">
  <img src="docs/images/hardware-architecture.webp" alt="OmniCore SDR hardware architecture" width="960" />
</p>

### RF and IQ data path

The AD9361 connects to the RF ports through matching and balun networks, and handles gain control, up/down conversion, A/D and D/A conversion, and digital filtering on chip. RX and TX IQ data move between the AD9361 and the Zynq PL over LVDS data lines with frame sync and interface clock; RF settings are configured over SPI and control lines.

After the PL arranges, buffers, and formats the IQ data, it passes it over a 32-bit UHSIF bus with handshake lines to the CH32H417, which sends it to the host over USB 3.0. The firmware supports a packed 12-bit format and an 8-bit format.

### Zynq and system peripherals

The Zynq-7020 PS handles RF initialization, configuration, board control, and system management, running either bare-metal no-OS or the board-side Linux. Its peripherals include DDR3L, QSPI flash, an SD card, Gigabit Ethernet, and the FT2232H-based JTAG / UART debug circuit.

**QSPI part choice:** the original design is annotated W25Q256, but the project's assembly notes call for **N25Q256 or W25Q128**. Whichever you fit must match the boot project and image size.

### USB and Type-C

The CH32H417 bridges high-speed data and handles device control. The Type-C port uses an HD3SS3220 for CC detection and SuperSpeed lane switching, with USB ESD protection. The high-speed data port and the FT2232H debug port serve data and debugging respectively.

The board runs from USB 5 V; the current available depends on the source, the cable, and the Type-C current advertisement.

### Reference clock and sync

- **On-board reference:** a 40 MHz oscillator provides the AD9361 reference clock.
- **External reference:** with an external 10 MHz applied, an ADF4002 phase-frequency detector and charge-pump loop disciplines the on-board oscillator; the AD9361 still runs from the 40 MHz reference.
- **PPS input:** used for frequency-offset and phase measurement, and for oscillator disciplining in the firmware.
- **External LO:** RX and TX each have their own external LO input; internal or external LO is selected per path in the device configuration.

With PPS only, the firmware tunes the oscillator through the CH32 DAC. With an external 10 MHz, the firmware releases the DAC tuning node and hands control to the ADF4002 loop. The reference clock, PPS, and external LO each serve a different purpose.

### Power architecture

The 5 V inputs from both USB ports are combined by an LTC4353 with external MOSFETs to form the main rail. Downstream, several buck converters, low-noise LDOs, and per-domain filtering supply the digital logic, DDR3L, RF, and peripherals.

| Power domain | Main parts | Purpose |
| --- | --- | --- |
| 5 V main bus | LTC4353 + external MOSFETs | Combines both USB inputs and feeds the downstream regulators |
| 1.0 V | LTM4622, two outputs in parallel | Zynq core and BRAM |
| 1.8 V | TPS82130 | Zynq auxiliary / some I/O, AD9361 interface, and RF LDO input |
| 3.3 V | TPS82130 | CH32, clocks, QSPI, SD, and other peripherals |
| 1.35 V | TPS82130 | DDR3L and Zynq DDR I/O |
| 1V3_A / 1V3_B | Two TPS7A94 | AD9361 RF supply domains |
| DDRVTT / VTTREF | TPS51200 | DDR termination supply and reference |

Rails are enabled in the order 1.0 V → 1.8 V → 3.3 V / 1.35 V.

<a id="design-files"></a>

## Project and schematic files

The hardware is designed in **Altium Designer**. Open the project from [OmniCore_SDR.PrjPcb](OmniCore_SDR.PrjPcb) to see the schematics, PCB, and libraries together.

### Project, PCB, and library

| File | Contents and purpose |
| --- | --- |
| [OmniCore_SDR.PrjPcb](OmniCore_SDR.PrjPcb) | Altium PCB project entry point; ties together the schematics, PCB, libraries, and project settings. |
| [OmniCore_SDR.PcbDoc](OmniCore_SDR.PcbDoc) | Main board PCB: board outline, placement, routing, stack-up, and design rules. |
| [OmniCore_SDR.IntLib](OmniCore_SDR.IntLib) | Integrated component library with the symbols, footprints, and models used by the project. |

### Schematics

| File | Contents and purpose |
| --- | --- |
| [AD9361.SchDoc](AD9361.SchDoc) | AD9361 main circuit: digital interface, control signals, and supply decoupling. |
| [AD9361_RF.SchDoc](AD9361_RF.SchDoc) | RF transmit/receive ports, SMA connectors, matching, and balun networks. |
| [PL_IO.SchDoc](PL_IO.SchDoc) | Zynq PL I/O and high-speed data connections, plus the button, RGB LED, fan control, and PPS signals. |
| [PS_IO.SchDoc](PS_IO.SchDoc) | Zynq PS I/O, boot configuration, QSPI, and system control. |
| [DDR3.SchDoc](DDR3.SchDoc) | Address, data, clock, and control for both DDR3L parts, with TPS51200 termination supply and decoupling. |
| [LAN_SD.SchDoc](LAN_SD.SchDoc) | RTL8211FD Gigabit Ethernet, RJ45, microSD, and QSPI flash. |
| [JTAG.SchDoc](JTAG.SchDoc) | FT2232H USB debug circuit, JTAG / UART connections, and its EEPROM. |
| [CH32H417_USB3.SchDoc](CH32H417_USB3.SchDoc) | CH32H417, UHSIF bus, USB 3.0 Type-C port, HD3SS3220, and protection. |
| [Clock.SchDoc](Clock.SchDoc) | 40 MHz on-board reference, external 10 MHz input, ADF4002 PLL and oscillator tuning, plus PPS and external RX / TX LO connections. |
| [Sys_Power.SchDoc](Sys_Power.SchDoc) | USB power combining, system buck converters, and low-noise RF supplies. |
| [ZYNQ_Power.SchDoc](ZYNQ_Power.SchDoc) | Zynq power domains, I/O bank supplies, and decoupling. |

### Repository files

| File | Contents and purpose |
| --- | --- |
| [README.md](README.md) | Hardware overview, project file index, PCB fabrication, and enclosure notes (this file). |
| [README.zh-CN.md](README.zh-CN.md) | Simplified Chinese version of this README. |
| [LICENSE](LICENSE) | Full text of the CERN-OHL-S-2.0 license for the hardware design. |
| [.gitignore](.gitignore) | Excludes Altium previews, history, logs, project outputs, and generated project-structure files. |

The repository holds design sources only; exported Gerber, drill, BOM, and pick-and-place files are not included. Export manufacturing data from the project at the version you build. `History/`, `__Previews/`, `Project Logs for */`, and `Project Outputs for */` are generated locally and are not part of the repository.

<a id="pcb"></a>

## PCB fabrication

These parameters come from the project's manufacturing notes. When ordering, go by the PCB project and exported files of the version you build.

| Item | Value |
| --- | --- |
| Layers | 8 |
| Material | FR4 |
| Finished thickness | 1.6 mm |
| Copper weight | 1 oz outer, 0.5 oz inner |
| Surface finish | ENIG |
| Minimum trace / space | 4 mil / 4 mil |
| Via drill / pad diameter | 8 mil / 16 mil, about 0.203 mm / 0.406 mm |
| Stack-up | JLCPCB 1080A / Huaqiu 1080 |

The board has BGA, QFN, and 0402 parts. RF traces, USB 3.0 differential pairs, AD9361 LVDS, and DDR3 routing all depend on the stack-up and impedance design; if you convert to another EDA format or change the stack-up, re-check footprints, rules, and trace parameters.

<a id="enclosures"></a>

## Enclosures and 3D models

The [3D Model](3D%20Model/) directory provides three mechanical options: a **CNC aluminum enclosure**, a **dual-layer acrylic protective plate set**, and an **FDM 3D-printed enclosure**. All STEP and DXF files use millimeter units; import STL files in millimeters as well.

### CNC aluminum enclosure

Directory: [3D Model/CNC](3D%20Model/CNC/). The updated CNC enclosure is a two-piece anodized aluminum design (`124.2 × 74.2 × 22.1 mm` assembled) with integrated heatsink fins, a recessed fan bay, full I/O and SMA cutouts, and three-face laser marking.

<p align="center">
  <img src="docs/images/cnc-enclosure-render-ports.jpg" alt="OmniCore SDR CNC aluminum enclosure render (ports side angled view)" width="800" />
</p>

<p align="center">
  <img src="docs/images/cnc-enclosure-render-rf.jpg" alt="OmniCore SDR CNC aluminum enclosure render (RF SMA side angled view)" width="800" />
</p>

<p align="center">
  <img src="docs/images/cnc-enclosure-render-top.jpg" alt="OmniCore SDR CNC aluminum enclosure render (top view)" width="800" />
</p>

| File | Contents and purpose |
| --- | --- |
| [OmniCoreSDR-CNC外壳装配模型.step](3D%20Model/CNC/OmniCoreSDR-CNC%E5%A4%96%E5%A3%B3%E8%A3%85%E9%85%8D%E6%A8%A1%E5%9E%8B.step) | Complete 3D assembly CAD model for the CNC upper and lower shells. |
| [OmniCoreSDR-CNC外壳制造说明.pdf](3D%20Model/CNC/OmniCoreSDR-CNC%E5%A4%96%E5%A3%B3%E5%88%B6%E9%80%A0%E8%AF%B4%E6%98%8E.pdf) | 4-page manufacturing package: exploded assembly and mating cross-section, upper shell machining and thread callouts, three-face laser marking views, and lower shell machining notes. |

Key fabrication notes (refer to the PDF drawing for full details):
- **Mating seam:** keep the outer parting edge between the upper and lower shells square (no external chamfer at the seam, `0.8 mm` internal rabbet); outer top and bottom perimeter edges use `C0.5` chamfer.
- **Threads and fasteners:** 9 tapped holes on the upper shell (`4× M3-6H` depth 11 mm at the corners, `2× M3-6H` depth 4 mm blind holes, and `3× M2-6H THRU` for the fan); 4 countersunk through-holes (`Ø3.2`, `Ø6.23` counterbore) on the lower shell.
- **Finish and marking:** CNC machining → anodizing → laser marking on the top (`OmniCore SDR`, `LOCK`, `DONE`, `RESET`, `RGB`, `USER`), left port face (`PPS`, `REF`, `USB3`, `DEBUG`), and right RF face (`TX2`, `RX2`, `RX1`, `TX1`).

### Dual-layer acrylic protective plates

Directory: [3D Model/Acrylic](3D%20Model/Acrylic/). A lightweight `120 × 70 mm` top/bottom `3 mm` laser-cut acrylic sandwich with an RJ45 cutout and internal mounting slots for a `20 × 20 × 6.25 mm` 3-hole fan.

<p align="center">
  <img src="3D%20Model/Acrylic/Assembly_Guide.png" alt="OmniCore SDR dual-layer acrylic protective plate assembly guide" width="800" />
</p>

| File | Contents and purpose |
| --- | --- |
| [Top_3mm.dxf](3D%20Model/Acrylic/Top_3mm.dxf) | 3 mm acrylic top plate laser-cutting profile (RJ45 relief cutout, `4× Ø3.4` M3 corner holes, and `3× 4.0 × 2.0 mm` fan mounting slots). |
| [Bottom_3mm.dxf](3D%20Model/Acrylic/Bottom_3mm.dxf) | 3 mm acrylic bottom plate laser-cutting profile. |
| [Top_1to1_Check.pdf](3D%20Model/Acrylic/Top_1to1_Check.pdf) | 1:1 A4 printable template (with 50 mm scale bar) to verify physical fan hole alignment before laser cutting. |
| [Assembly_Guide.png](3D%20Model/Acrylic/Assembly_Guide.png) | Top dimensions and side-view stack-up / clearance diagram (`13.00 mm` nominal height, `2.15 mm` fan-to-U1 clearance, `3.95 mm` bottom clearance). |

### FDM 3D-printed enclosure

Directory: [3D Model/FDM](3D%20Model/FDM/). Provided in both STEP and STL formats for 3D printing.

| File | Part and purpose |
| --- | --- |
| [FDM_Upper.step](3D%20Model/FDM/FDM_Upper.step) / [FDM_Upper.stl](3D%20Model/FDM/FDM_Upper.stl) | 3D-printed upper shell. |
| [FDM_Lower.step](3D%20Model/FDM/FDM_Lower.step) / [FDM_Lower.stl](3D%20Model/FDM/FDM_Lower.stl) | 3D-printed lower shell that holds and mounts the PCB. |
| [FDM_Button.step](3D%20Model/FDM/FDM_Button.step) / [FDM_Button.stl](3D%20Model/FDM/FDM_Button.stl) | External button cap. |
| [FDM_Button_Carrier.step](3D%20Model/FDM/FDM_Button_Carrier.step) / [FDM_Button_Carrier.stl](3D%20Model/FDM/FDM_Button_Carrier.stl) | Button carrier for positioning and mounting the button cap. |

<a id="hardware-photos"></a>

## Hardware photos

<p align="center">
  <img src="docs/images/board-photo-angled.jpg" alt="OmniCore SDR Rev2.8-β assembled hardware photo (angled view)" width="800" />
</p>

<p align="center">
  <img src="docs/images/board-photo-top.jpg" alt="OmniCore SDR Rev2.8-β assembled hardware photo (top view; RF connectors on the right: TX1, RX1, RX2, TX2)" width="800" />
</p>

<a id="related-projects"></a>

## Related repositories

| Repository | Contents |
| --- | --- |
| [OmniCore-SDR-Hardware](https://github.com/Liren66/OmniCore-SDR-Hardware) | This repository: Altium Designer project, schematics, PCB, component library, and CNC / Acrylic / FDM enclosure files. |
| [OmniCore-SDR-Firmware](https://github.com/Liren66/OmniCore-SDR-Firmware) | Zynq-7020 / AD9361 FPGA and no-OS firmware, CH32H417 USB 3.0 bridge firmware, and FT2232 JTAG EEPROM tool. |
| [OmniCore-SDR-Host](https://github.com/Liren66/OmniCore-SDR-Host) | Cross-platform (Windows / Linux / macOS) host runtime library, `och` CLI, C/C++ SDK, SoapySDR plugin, and MATLAB / Simulink toolbox. |
| [OmniCore-SDR-Linux](https://github.com/Liren66/OmniCore-SDR-Linux) | Board-side Linux image: the SDK command firmware in user space (USB 3.0 / OCH unchanged) plus libiio over Ethernet. |
| [OmniCore-SDR-GNURadio](https://github.com/Liren66/OmniCore-SDR-GNURadio) | Pure-Python GNU Radio 3.9/3.10 USB source and sink blocks (`omnicore-gr`) via OmniCore Host for Windows, Linux, and macOS. |
| [OmniCore-SDR-SDRPlusPlus](https://github.com/Liren66/OmniCore-SDR-SDRPlusPlus) | SDR++ fork with a native OmniCore SDR (AD9361) source through OmniCore Host for Windows, Linux, macOS, and Android. |
| [OmniCore-SDR-OnAir](https://github.com/Liren66/OmniCore-SDR-OnAir) | OnAir fork with native RX, TX, full duplex, and RSSI through OmniCore Host. |
| [cuRF-stream](https://github.com/oy159/cuRF-stream) | Real-time wideband spectrum occupancy and signal recognition on a laptop GPU, fed by OmniCore SDR. |

<a id="license"></a>

## License

The hardware design is released under **CERN-OHL-S-2.0** (CERN Open Hardware Licence Version 2, strongly reciprocal). Follow its terms when you copy, modify, manufacture, or distribute the design or products based on it.

Full text: [LICENSE](LICENSE); reference text: [SPDX · CERN-OHL-S-2.0](https://spdx.org/licenses/CERN-OHL-S-2.0.html). Software, firmware, and third-party components are covered by the licenses and copyright notices in their own repositories.
