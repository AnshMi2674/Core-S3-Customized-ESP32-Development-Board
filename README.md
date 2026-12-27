# Core-S3 — Custom ESP32-S3 Development Board

**Core-S3** is a custom development-board design built around the **ESP32-S3-WROOM-1-N16R8** module. It integrates wireless connectivity, USB-C programming and power, power management, GPIO expansion, and a CAN interface into a two-layer PCB.

The project focuses on the complete hardware design of a microcontroller development board, from the selection of individual components and supporting circuits to schematic design and PCB layout.

> **Project status:** Completed as an engineering design demonstration. The schematic and two-layer PCB layout have been completed and CAD-checked. The board has not been fabricated or physically tested.

## Features

- ESP32-S3-WROOM-1-N16R8 with 16 MB Flash and 8 MB Octal-SPI PSRAM.
- Wi-Fi and Bluetooth connectivity.
- USB Type-C for power, native USB programming, and USB Serial/JTAG debugging.
- Protected USB VBUS input and dedicated USB data-line ESD protection.
- 5 V to 3.3 V power conversion using a synchronous buck regulator.
- GPIO breakout for external peripherals.
- CAN communication through an external transceiver.
- Manual BOOT and RESET controls.
- Dedicated power and firmware-controlled status LEDs.
- Two-layer PCB layout.

## Hardware Architecture

| Block | Component / Implementation | Design Decision |
|---|---|---|
| MCU | ESP32-S3-WROOM-1-N16R8 | Selected for integrated Wi-Fi, Bluetooth, native USB, and TWAI controller support. The module also includes Flash, PSRAM, and an onboard PCB antenna. |
| Power regulation | TPS62162 | A synchronous buck converter was selected instead of a linear regulator to reduce power-conversion losses when stepping down from 5 V to 3.3 V. |
| USB-C VBUS protection | TPD1S514-1 | Provides overvoltage, ESD, and surge protection on the incoming USB power path. |
| USB data protection | TPD2EUSB30A | Dedicated ESD protection for USB D+ and D−, separate from VBUS protection. |
| CAN transceiver | SN65HVD230 | Provides the physical differential CAN interface for the ESP32-S3's TWAI controller. |
| Boot and reset | EN RC network and push buttons | Provides manual reset and BOOT control without a separate USB-to-UART auto-reset circuit. |
| Wi-Fi supply support | Local 10 µF capacitor with additional decoupling | Supports the module's local supply during rapid changes in current demand. |
| Indicators | Power LED and GPIO13 status LED | Provides power indication and a firmware-controlled status output. |

### Power Architecture

The board uses USB-C as its primary power input.

`USB-C VBUS → TPD1S514-1 → Protected 5 V → TPS62162 → 3.3 V rail`

The regulated 3.3 V rail supplies the ESP32-S3 module, CAN transceiver, LEDs, and other board circuitry.

The design uses a fixed-output TPS62162 buck converter with its external power-stage components based on TI's recommended 3.3 V application circuit.

The confirmed aggregate 3.3 V design-current budget is **630 mA**.

### USB-C Interface

A single USB-C connector is used for both board power and the ESP32-S3's native USB interface.

- GPIO20 → USB D+
- GPIO19 → USB D−
- Separate 5.1 kΩ Rd resistors on CC1 and CC2.
- 0 Ω series-link placeholders on the USB data lines.
- Separate protection circuits for VBUS and USB data lines.

The design does not implement USB-C source-current advertisement detection or dynamic input-current management. The board's current budget therefore does not establish compatibility with every USB power source.

### CAN Interface

The ESP32-S3's TWAI controller is connected to an **SN65HVD230** transceiver, which provides the physical CANH and CANL interface.

- CAN_TX → GPIO4
- CAN_RX → GPIO5
- Local 100 nF transceiver decoupling.
- Mutually exclusive RS mode-selection branches.
- Provision for selectable 120 Ω termination across CANH and CANL, intended to be enabled only when the board is at a physical end of the bus.
- Two-pin CANH/CANL connector.

The interface is intended for Classical CAN 2.0. CAN FD is not supported by the ESP32-S3 TWAI controller. Connector-side CAN transient and ESD protection has not been implemented.

### GPIO and Boot Configuration

GPIO headers expose the available module pins for external peripherals. Pins with dedicated functions or boot-time restrictions require attention when connecting external circuitry.

GPIO35, GPIO36, and GPIO37 are reserved for the N16R8 module's Octal-SPI PSRAM and must not be used as general-purpose GPIOs. GPIO0, GPIO3, GPIO45, and GPIO46 are strapping pins; GPIO19 and GPIO20 are assigned to native USB.

The board includes separate manual BOOT and RESET switches, with an RC network on the EN pin.

## PCB Design

The schematic was translated into a **two-layer PCB** in Altium Designer. Component placement and routing were completed for the declared CAD demonstration scope.

The layout incorporates the ESP32-S3 module, USB-C connector, CAN output, BOOT/RESET switches, indicator LEDs, and GPIO headers.

### PCB Routing

<img width="902" height="650" alt="image" src="https://github.com/user-attachments/assets/e9597348-41f1-4078-b668-dc0b7b166a81" />

### 3D Board View

<img width="1047" height="737" alt="image" src="https://github.com/user-attachments/assets/97b78608-c9cd-4400-bede-1ce2a295becd" />

## Design Validation and Status

The project was checked using Altium's schematic validation and PCB Design Rule Check.

| Check | Result |
|---|---|
| Altium project validation | No remaining reported errors |
| PCB layers | 2 |
| DRC warnings | 0 |
| DRC rule violations | 0 |
| Unrouted nets | 0 |

These results establish that the design passed the configured CAD checks. They do not establish physical or electrical performance, fabrication readiness, or compliance with a particular manufacturer's process.

The board has **not** been fabricated or physically tested. USB enumeration, Wi-Fi performance, CAN communication, power measurements, thermal behaviour, and boot-cycle testing remain unperformed.

## Documentation

For the complete engineering record, refer to:

**[`Docs/Core-S3_Engineering_Design_Logbook_COMBINED.docx`](Docs/Core-S3_Engineering_Design_Logbook_COMBINED.docx)**

The logbook contains the detailed design rationale, component-selection decisions, calculations, datasheet references, schematic review, PCB constraints, validation evidence, and outstanding limitations.

## Tools

- **EDA:** Altium Designer Professional 26.10.1
- **Microcontroller platform:** ESP32-S3
- **Design:** Schematic capture and two-layer PCB layout

---

*Core-S3 is an engineering design demonstration, not a fabricated or physically validated development board.*
