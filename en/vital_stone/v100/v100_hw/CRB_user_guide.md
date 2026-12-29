---
title: V100 CRB User Guide
sidebar_position: 1
---

# V100 CRB User Guide

## 1. Safety Information

- **Electrical safety:** Before connecting power, verify that the supply voltage and polarity meet the requirements in this guide. Incorrect connections can damage the board and may result in fire or personal injury.
- **ESD protection:** This board contains electrostatic-discharge-sensitive components. Wear an antistatic wrist strap when handling the board. Attach the strap to the chassis and place the chassis on an ESD-safe workbench.
- **Hot surfaces:** Some components, such as processors and power ICs, can become very hot during operation. Do not touch the board while it is powered on to avoid burns.
- **Hot swap:** Only drives on the front backplane and PSU modules support hot swapping. Replace all other components and cables only when the system is powered off.
- **Operating environment:** Install the CRB in the appropriate chassis. Operate it in a dry, well-ventilated environment. Do not use it in humid, dusty, or corrosive environments.

## 2. Product Overview

### 2.1. Product Introduction

The CRB is an evaluation and reference-design board for the V100 processor. It supports functional and performance validation of V100 processor modules.

The CRB also provides a reference design for a general-purpose dual-socket 2U server for enterprise applications, cloud computing, virtualization, databases, and storage. The server provides high performance, reliability, and expandability for a range of workload requirements.

### 2.2. Key Features

#### 2.2.1. CPU

- CPU: Two SpacemiT V100 processors
- Cores: 46 cores per processor; 92 cores total
- Frequency: 2.43 GHz
- AI compute performance: 25 TOPS INT8 per processor; 50 TOPS total
- PCIe: PCIe Gen5 (32 GT/s), 52 lanes per processor

#### 2.2.2. Memory

- Type: DDR5 ECC Registered DIMM (RDIMM)
- Maximum data rate: 4800 MT/s
- Capacity: Eight DDR5 RDIMMs (1 DPC) per processor; 16 slots total; maximum capacity of 2 TB

#### 2.2.3. Storage

- Drive types: SATA and NVMe SSDs
- Drive support: Up to four 2.5-inch SATA SSDs, eight U.2 NVMe SSDs, and one M.2 NVMe SSD
- RAID support: SATA 3.0 RAID 0/1

#### 2.2.4. Networking

- One BMC-provided 1 GbE management port
- Two standard PCIe NICs through riser cards
- One OCP 3.0 NIC

#### 2.2.5. Expansion I/O

- One x16 riser for a double-width, half-length PCIe GPU card
- Three x8 risers for two standard x8 PCIe NICs and one RAID card
- One OCP connector for an OCP NIC

#### 2.2.6. Power

- 1+1 1600 W redundant hot-swappable power supplies

#### 2.2.7. Cooling System

- Processor TDP: 120 W 
- Six 60 mm x 56 mm fans with a maximum speed of more than 20,000 RPM

#### 2.2.8. Management Features

- Remote management: SPS1202 BMC OCP card support
- Monitoring: Real-time system monitoring, including temperature, voltage, power consumption, and fan speed
- Alerts: Hardware fault alert support

#### 2.2.9. Chassis Design

- Form factor: 2U rack-mount chassis for standard 19-inch racks
- Material: High-strength steel for structural rigidity
- Front panel: Power button, reset button, system health LED, UID button and LED, two USB ports, and a VGA port
- Rear panel: UID button and LED, power inlets, network ports, a VGA port, and two USB ports

## 3. System Overview

### 3.1. Chassis Layout

![](./static/Chassis_Layout_Diagram.png)

1. Chassis base
2. Front drive module
3. Fan assembly
4. Motherboard assembly
5. PCIe expansion module
6. PCIe expansion module
7. Rear drive module
8. Rear drive module
9. Rear window assembly
10. Cable management bracket

> **Note:** Labels 5 and 8 in the illustration do not match the accompanying descriptions. Refer to the descriptions in this list.

### 3.2. System Block Diagram

![](./static/system_diagram.png)

### 3.3. Rear Panel

![](./static/Rear_Panel_Layout_Diagram.png)

| Item | Description | Item | Description |
|--|--|--|--|
| 1 | Debug I/O card slot | 2 | BMC Type-C debug port (USB to BMC UART5) |
| 3 | Dual USB 3.0 Type-A ports (CPU0 PCIe A to USB) | 4 | BMC 1 GbE management port |
| 5 | VGA DB15 port | 6 | OCP NIC slot |
| 7 | UID button and LED | 8 | PSU0 bay |
| 9 | PSU1 bay | 10 | PCIe NIC slot |
| 11 | PCIe NIC slot | 12 | RAID card slot |
| 13 | GPU card slot | 14 | Rear drive bay 2 (reserved) |
| 15 | Rear drive bay | | |

### 3.4. Front Panel

![](./static/Front_Panel_Layout_Diagram.png)

| Item | Description | Item | Description |
|--|--|--|--|
| 1 | Power button and power-status LED | 2 | System health LED |
| 3 | Not used | 4 | Not used |
| 5 | UID button and LED | 6 | CPU reset button |
| 7 | Not used | 8 | Not used |
| 9 | Not used | 10 | VGA DB15 port |
| 11 | Dual USB 3.0 ports (CPU0 PCIe A to USB) | | |

## 4. CRB Motherboard

### 4.1. Motherboard Block Diagram

![](./static/CRB_motherboard_logic_diagram.png)

### 4.2. Motherboard Silkscreen Diagram

![](./static/CRB_Motherboard_Silkscreen_Diagram.png)

### 4.3. Motherboard Interfaces

#### 4.3.1. DDR

The CRB supports up to 16 DDR5 RDIMMs. The memory slot population for the two processors must be identical, and all DIMMs must use the same manufacturer and model.

![](./static/DDR_interface.png)

#### 4.3.2. PCIe

- CPU0 PCIe A lanes x2 x1 x1 connect respectively to the M.2 M-key socket, BMC, and PCIe-to-USB controller.
- CPU0 PCIe D lanes 8-15 and CPU1 PCIe C lanes 8-15 are used for chip-to-chip (C2C) communication.
- All remaining PCIe interfaces connect to x8 MCIO connectors, as listed below.

| CPU | PCIe lanes | MCIO | Connector | Function |
|--|--|--|--|--|
| CPU0 | PCIe B lanes 0-7 | MCIO7 | J43 | Connect an x8-lane riser cable for a PCIe NIC. |
| CPU0 | PCIe B lanes 8-15 | MCIO8 | J44 | Connect an x8-lane riser cable for a PCIe NIC. |
| CPU0 | PCIe C lanes 0-7 | MCIO1 | J45 | Option 1: Connect an MCIO cable to the drive backplane to control one SSD.<br>Option 2: Connect an x8-lane riser cable for a PCIe RAID card. |
| CPU0 | PCIe C lanes 8-15 | MCIO2 | J46 | Connect an MCIO cable to the drive backplane to control two SSDs. |
| CPU0 | PCIe D lanes 0-7 | MCIO3 | J47 | Connect an MCIO cable to the drive backplane to control one SSD. |
| CPU1 | PCIe A lanes 0-3 | MCIO11 | J53 | Reserved for PCIe A compliance testing only. |
| CPU1 | PCIe B lanes 0-7 | MCIO9 | J48 | Connect an x16-lane riser cable for a PCIe GPU card. |
| CPU1 | PCIe B lanes 8-15 | MCIO10 | J49 | Connect an x16-lane riser cable for a PCIe GPU card. |
| CPU1 | PCIe C lanes 0-7 | MCIO4 | J50 | Connect an MCIO cable to the drive backplane to control one SSD. |
| CPU1 | PCIe D lanes 0-7 | MCIO6 | J51 | Connect an MCIO cable to the drive backplane to control one SSD. |
| CPU1 | PCIe D lanes 8-15 | MCIO5 | J52 | Connect an MCIO cable to the drive backplane to control one SSD. |

- To use an OCP NIC, connect MCIO8 to MCIO12 (J141) with an MCIO cable.

#### 4.3.3. Power Connectors

| Module | Connector | Description |
|--|--|--|
| Front backplane | J127, J128 | One connector is redundant and can be used to connect a second backplane for testing. |
| Fan board | J74, J75 | V1 and V2 support six fans with a maximum power of 500 W. |
| Fan board | J168 | V3 adds J168 and supports up to 12 fans with a maximum power of 1000 W. |
| Rear backplane | J117, J118 | One connector is redundant and can be used to connect a second backplane for testing. |
| Rear backplane | J117 | In V2, J117 is changed to an 8-pin backplane power connector. |
| Rear backplane | J170 | V3 adds J170 as an 8-pin backplane power connector. |
| Riser cable | J150, J151, J152 | 6-pin riser cable power connector (250 mm) |
| Riser cable | J139 | 4-pin riser cable power connector (600 mm); in V3, J139 is changed to a 6-pin riser cable power connector. |
| Riser cable | J166, J167 | V2 adds two 6-pin riser cable power connectors. |
| Riser cable | J169 | V3 adds J169 as a 6-pin riser cable power connector. |
| GPU card | J119 | V1 supports one 600 W GPU. |
| GPU card | J165 | V2 and V3 add J165 and support up to two 600 W GPUs. |

#### 4.3.4. Other Interfaces

For other pin-header interfaces, refer to the schematic.

### 4.4. Mode Configuration

The CRB supplied with the system is preconfigured and normally requires no changes.

#### 4.4.1. Primary/Secondary Configuration

By default, the CRB is configured for dual-processor mode (`MULTI CHIP`), with CPU0 as the Master and CPU1 as the Slave. To change the Master/Slave configuration, adjust the corresponding resistors.

| Pin | High | Low |
|--|--|--|
| MODE | MULTI | SINGLE |
| ID | SLAVE | MASTER |

![](./static/multi_chip_set.png)

#### 4.4.2. Boot Mode

| Function | Connector | Description |
|--|--|--|
| CPU0 boot mode | J60 | ![](./static/J60.png) |
| CPU1 boot mode | J61 | ![](./static/J61.png) |

| Design Note: Boot Mode Truth Table | | |
|--|--|--|
| SEL0 | SEL1 | Mode |
| L | L | RCPU, BROM/SPI NOR |
| L | H | RCPU, SPI XIP (eFuse configuration required) |
| H | X | ACPU (eFuse configuration required) |

#### 4.4.3. BIOS Flash Selection

CPU0 has primary and secondary BIOS flash devices. Both can be updated through the BMC.

![](./static/bypass_switch.png)

Use J58 to manually set the flash access path:

| Connector | Option |
|--|--|
| J58 | Option 1 (default): No jumper installed; CPU0 to primary BIOS flash. |
| J58 | Option 2: Jumper pins 5 and 6 only; CPU0 to secondary BIOS flash. |
| J58 | Option 3: Jumper pins 3 and 4 only; BMC to primary BIOS flash. |
| J58 | Option 4: Jumper pins 3 and 4, and pins 5 and 6; BMC to secondary BIOS flash. |
| J58 | Option 5: Jumper pins 1 and 2 only; bypass the MUX and, together with resistor settings, test the maximum QSPI rate. |

> **Note:** The J58 manual settings are for debugging only. In production use, do not install jumpers; the BMC controls the flash access path.

![](./static/bios_flash.png)

#### 4.4.4. LPC/eSPI Selection

J129 is the connector for the CPU0 LPC bus, J130 is the connector for the BMC multiplexed LPC/eSPI bus, and J131 is the connector for the CPU0 eSPI bus.

- For direct LPC communication between CPU0 and the BMC, use jumper wires to connect pins 1-9 of J129 to pins 1-9 of J130.
- For direct eSPI communication between CPU0 and the BMC, use jumper wires to connect pins 1-9 of J131 to pins 1-9 of J130.
- For DFX, J131 is the connector for DFX JTAG.

> **Note:** The `SEL` signal controls whether the BMC uses LPC or eSPI. Switch the interface only when power is removed.

![](./static/LPC_eSPI.png)

#### 4.4.5. JTAG Configuration

##### 4.4.5.1. Connection

Use a debugger such as J-Link to connect to J59 (1.8 V logic level) for JTAG debugging.

##### 4.4.5.2. Daisy-Chain Configuration

By default, the CRB JTAG interface is daisy-chained through CPU0 and CPU1. To connect only CPU0, modify the resistor configuration.

| Design Note | |
|--|--|
| Daisy chain | NC：R1266 |
| Bypass CPU1 | NC：R1265，R1260，R1262，R1264，R1268，R1270 |

#### 4.4.6. Test Mode Configuration

| Function | Connector | Description |
|--|--|--|
| CPU0 test mode | J62 | ![](./static/J62.png) |
| CPU1 test mode | J63 | ![](./static/J63.png) |
| DFX JTAG | J131 | |
| B2-B27 test points | | ![](./static/B2-B27.png) |
| PVT test points | J156<br>J157<br>J158<br>J159<br>J160<br>J161<br>J162<br>J163 | ![](./static/PVT.png) |

### 4.5. CRB Power States

| |  |  |
|--|--|--|
| G3 | Power Off (mechanical off / deep sleep) | No 220 V AC input is connected. Only the RTC on the motherboard is operating. |
| S5 | Soft off / standby | The system is off and the processors are unpowered. The system can be awakened by the power button or network. Standby rails remain active for devices such as the CPLD and BMC. |
| S4 | Hibernate | Memory contents are saved to disk and the system enters deep hibernation. |
| S3 | Sleep | The processors stop operating, while memory remains powered to retain its contents. |
| S0 | Working | The system is fully operational. |
| S0ix | Idle low-power state | A software-directed low-power state within S0. |

When 220 V AC power is connected to the chassis, the CPLD starts automatically. After initialization, it enables the standby power rails and checks the BMC status. If all checks pass, `led_power_yellow` illuminates to indicate that the server has entered the S5 standby state.

After receiving a power-on request from the power button or BMC, the CPLD enables the processor power rails in the specified sequence and checks the power-good signals. When the core power-good signal is high, it deasserts the BIOS and processor reset signals in sequence, then illuminates `led_power_green` to indicate that the server has entered the S0 working state.

### 4.6. Buttons and LEDs

![](./static/LED_introduce.png)

## 5. BMC Daughter Card

The following figure shows the BMC daughter card outline and its main components.

![](./static/BMC_overview.png)

## 6. Getting Started

For normal use, install the CRB in its chassis. Before connecting 220 V AC power, complete the required configuration and install the daughter cards and processors. When operating the board outside a chassis, provide adequate cooling to prevent processor damage from overheating.

### 6.1. Apply Power (G3 to S5)

Connect 220 V AC power to the chassis. Check the power button on the left rack ear or the `POWER` LED (D164) on the right side of the motherboard. A flashing yellow LED indicates that the server is transitioning to S5. A steady yellow LED indicates that the server is in S5; the system can then be powered on or off and can communicate with the BMC.

### 6.2. Power On (S5 to S0)

In the S5 state, power on the server using one of the following methods:

1. Briefly press the power button on the left rack ear.
2. Briefly press the `POWER` button (SW6) on the right side of the CRB motherboard.
3. Use the BMC to send a power-on command to the CPLD over I2C.
4. Have the BMC assert a falling edge on the `bmc_onctrl` signal to notify the CPLD of the power-on request.

After receiving a power-on request, the CPLD powers on the processors according to their required power sequence. Check the power button on the left rack ear or the `POWER` LED (D163) on the right side of the motherboard. A flashing green LED indicates that the server is transitioning to S0. A steady green LED indicates that the server is in S0, power-on is complete, and the processors are starting.

### 6.3. Power Off (S0 to S5)

In the S0 state, power off the server using one of the following methods:

1. Initiate a system shutdown through the operating system.
2. Press and hold the power button on the left rack ear for more than 6 seconds.
3. Press and hold the `POWER` button (SW6) on the right side of the CRB motherboard for more than 6 seconds.
4. Use the BMC to send a power-off command to the CPLD over I2C.
5. Have the BMC assert a falling edge on the `bmc_onctrl` signal to notify the CPLD of the power-off request.

After receiving a power-off request, the CPLD powers down the processors in sequence. When power-down is complete, the yellow `POWER` LED remains on, indicating that the server has entered S5.

> **Note:** Use method 1 for a normal shutdown. Methods 2-5 force a shutdown and should be used only when the processor is unresponsive.

### 6.4. Remove Power (S5 to G3)

While the server is in S5, disconnect the 220 V AC input power.
