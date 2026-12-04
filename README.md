# 6gend-mb-1

STM32U0-Based Motherboard for the END Platform
Part of the **AMBIENT-6G Energy Neutral Device (END) Platform**.
https://github.com/AMBIENT-6G/END-Platform

## Overview

The **6gend-mb-1** is the central processing board of the END Platform. It hosts an **STM32U031** ultra-low-power microcontroller and provides standardized interfaces for connecting sensing, actuation, wireless communication, energy storage, and power management daughter boards.

The motherboard is designed to support rapid prototyping and evaluation of energy-neutral embedded systems. Multiple daughter board connectors expose common interfaces such as I²C, SPI, GPIOs, interrupt lines, power rails, and battery connections, enabling modular system development.

A key feature of the board is its configurable signal routing architecture. Through the use of **0 Ω resistor links**, peripheral signals can be reassigned between daughter board connectors, providing flexibility without requiring PCB redesigns.

## Features

- **STM32U031F8** ultra-low-power ARM Cortex-M0+ microcontroller
- Modular architecture with dedicated daughter board connectors
- Configurable signal routing using 0 Ω resistor links
- Shared I²C and SPI interfaces
- Dedicated interrupt and control signals
- **SWD** programming and debugging interface
- 32.768 kHz crystal oscillator for RTC and low-power timing
- Separate **VCC** and **VBAT** power domains
- Extensive test point coverage for debugging and validation
- Designed for energy-neutral embedded system research and development 【1-9b4be1】

## Board Image

![Picture of the PCB design in KiCAD](6gend-mb-1.png)

## Hardware Architecture

### STM32U031 Microcontroller

The motherboard is built around the **STM32U031F8** microcontroller from STMicroelectronics. The STM32U0 family was selected for its combination of:

- Low cost
- Ultra-low-power operation
- Modern peripheral set
- Small PCB footprint
- Long battery-life suitability

The MCU acts as the central controller of the END Platform and coordinates all connected daughter boards. 【1-9b4be1】

### Daughter Board Interfaces

The motherboard exposes dedicated connectors for platform expansion:

| Connector | Function |
|------------|----------|
| SENSE | Sensor daughter boards |
| ACTUATE | Actuator daughter boards |
| RF | Radio communication modules |
| STORAGE | Energy storage modules |
| POWER | Energy harvesting and power management modules |

These connectors provide access to communication interfaces, control signals, and power rails to support a wide range of hardware configurations. 【1-9b4be1】

### Flexible Signal Routing

A defining feature of the motherboard is its configurable routing network based on **0 Ω resistors**. Rather than permanently assigning peripheral functions to specific connectors, signals can be rerouted by modifying resistor populations.

This approach enables:

- Alternative SPI mappings
- Alternative I²C mappings
- Flexible GPIO allocation
- Custom interrupt routing
- Evaluation of different daughter board combinations

The result is a highly adaptable research platform that can be reconfigured without requiring new motherboard revisions. 【1-9b4be1】

### Clocking

A dedicated **32.768 kHz crystal oscillator** provides accurate low-frequency timing for:

- Real-time clock functionality
- Periodic wake-up scheduling
- Low-power operation
- Long-term timing accuracy

These capabilities are particularly important for energy-neutral and battery-powered applications. 【1-9b4be1】

### Power Domains

The motherboard distributes two primary supply rails throughout the platform:

| Rail | Description |
|--------|----------|
| VCC | Main regulated system supply |
| VBAT | Battery or energy storage supply |

Both rails are available to daughter boards, enabling experiments with different power-management and energy-harvesting architectures. 【1-9b4be1】

## Development and Debugging

The board includes a dedicated **Serial Wire Debug (SWD)** interface for firmware development and system debugging.

The SWD interface supports:

- Firmware programming
- Source-level debugging
- Breakpoint handling
- Register and memory inspection
- Real-time system analysis

In addition, multiple test points are available throughout the design to simplify hardware validation and troubleshooting. 【1-9b4be1】

## Typical Applications

The motherboard serves as the foundation for:

- Energy-neutral IoT research
- Wireless sensing platforms
- Energy harvesting experiments
- Embedded software development
- Hardware prototyping
- Low-power system characterization
- Academic research and education
- Rapid evaluation of sensing and communication technologies

## Design Status

**Status: Under Development**

The hardware has been:

- Designed
- Manufactured
- Assembled

Current activities include:

- Hardware validation
- Firmware development
- Platform integration
- Power consumption characterization
- Daughter board compatibility testing

## License

### CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)

This project is released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal**.

You may:

- Study the design
- Modify the design
- Manufacture the design
- Distribute the design

provided that derivative hardware designs remain available under the same license.

A copy of the license can be obtained from:

https://cern-ohl.web.cern.ch/

## Citation

If you use this design in academic work, please cite:

*6gend-mb-1: STM32U0-Based Motherboard for the AMBIENT-6G END Platform*  
DRAMCO Research Group, KU Leuven.

## Contact

**DRAMCO Research Group**  
KU Leuven – Ghent Campus  
Gebroeders De Smetstraat 1  
9000 Ghent  
Belgium

END Platform Repository:  
https://github.com/AMBIENT-6G/END-Platform