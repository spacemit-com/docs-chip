---
title: V100 Hardware Reference Guide
sidebar_position: 4
---

# V100 Hardware Reference Guide

## 1. Overview
### 1.1. Chip Functional Block Diagram
![](./static/block%20diagram.png)

### 1.2. Reference Design Board Block Diagram
![](./static/reference_design_board.png)

## 2. Power Architecture and Design
### 2.1. Power Domains
| Module | Power Rail | Min. Operating Voltage (V) | Typ. Operating Voltage (V) | Max. Operating Voltage (V) | Ripple Requirement (mV) | Maximum Current (A) | Power-Up Sequence | Notes |
|--|--|--|--|--|--|--|--|--|
| CPU core | VDD_CPU | 0.76 | 0.8 | 0.84 | 24 | 192 | 6 | 2.0 GHz |
| CPU core | VDD_CPU | 0.95 | 1 | 1.05 | 30 | 192 | 6 | 2.4 GHz |
| AP core | VDD_AP | 0.76 | 0.8 | 0.84 | 40 | 100 | 1 | |
| DDR | VAA18_DDR_R | 1.71 | 1.8 | 1.89 | 36 | 0.05 | 4 | R: CH-ABCD; L: CH-EFGH |
| DDR | VAA18_DDR_L | 1.71 | 1.8 | 1.89 | 36 | 0.05 | 4 | R: CH-ABCD; L: CH-EFGH |
| DDR | VDDQ11_DDR_R | 1.06 | 1.1 | 1.17 | 30 | 4 | 4 | R: CH-ABCD; L: CH-EFGH |
| DDR | VDDQ11_DDR_L | 1.06 | 1.1 | 1.17 | 30 | 4 | 4 | R: CH-ABCD; L: CH-EFGH |
| DDR | VDD08_DDRPLL_A/B/C/D (4 rails) | 0.76 | 0.8 | 0.84 | 24 | 0.1 | 5 | R: CH-ABCD; L: CH-EFGH |
| DDR | VDD08_DDRPLL_E/F/G/H (4 rails) | 0.76 | 0.8 | 0.84 | 24 | 0.1 | 5 | R: CH-ABCD; L: CH-EFGH |
| DDR | AVDD18_DDRPLL_A/B/C/D (4 rails) | 1.71 | 1.8 | 1.89 | 40 | 0.05 | 5 | R: CH-ABCD; L: CH-EFGH |
| DDR | AVDD18_DDRPLL_E/F/G/H (4 rails) | 1.71 | 1.8 | 1.89 | 40 | 0.05 | 5 | R: CH-ABCD; L: CH-EFGH |
| PCIe | VP09_PCIe A | 0.875 | 0.9 | 0.95 | 36 | 1.45 | 4 | |
| PCIe | VP09_PCIe B | 0.875 | 0.9 | 0.95 | 36 | 5.8 | 4 | |
| PCIe | VP09_PCIe C | 0.875 | 0.9 | 0.95 | 36 | 5.8 | 4 | |
| PCIe | VP09_PCIe D | 0.875 | 0.9 | 0.95 | 36 | 5.8 | 4 | |
| PCIe | VPH18_PCIe A | 1.71 | 1.8 | 1.89 | 40 | 0.5 | 4 | |
| PCIe | VPH18_PCIe B | 1.71 | 1.8 | 1.89 | 40 | 2 | 4 | |
| PCIe | VPH18_PCIe C | 1.71 | 1.8 | 1.89 | 40 | 2 | 4 | |
| PCIe | VPH18_PCIe D | 1.71 | 1.8 | 1.89 | 40 | 2 | 4 | |
| PLL | VDD08_PLL | 0.76 | 0.8 | 0.84 | 24 | 0.5 | 5 | |
| PLL | AVDD18_PLL | 1.71 | 1.8 | 1.89 | 40 | 0.25 | 5 | |
| I/O | VDDIO18_AP | 1.71 | 1.8 | 1.89 | 50 | 2 | 2 | |
| I/O | AVDD18_PVT | 1.71 | 1.8 | 1.89 | 50 | 0.05 | 2 | |
| I/O | AVDD18_EFUSE | 1.71 | 1.8 | 1.89 | 50 | 0.1 | 2 | |
| I/O | VDDIO33_AP | 3.15 | 3.3 | 3.45 | 100 | 0.5 | 3 | |

### 2.2. Board-Level Power-Rail Consolidation
Power rails in the same voltage domain and with the same power-up sequence may be combined, provided that power-integrity requirements are met. The following combinations are recommended:

- Combine VAA18_DDR_R and VAA18_DDR_L.
- Combine VDD08_DDRPLL_A/B/C/D/E/F/G/H and VDD08_PLL.
- Combine AVDD18_DDRPLL_A/B/C/D/E/F/G/H and AVDD18_PLL.
- Combine VDDIO18_AP, AVDD18_PVT, and AVDD18_EFUSE.
- Combine VP09_PCIe A and VP09_PCIe B.
- Combine VP09_PCIe C and VP09_PCIe D.
- Combine VPH18_PCIe A and VPH18_PCIe B.
- Combine VPH18_PCIe C and VPH18_PCIe D.

### 2.3. Power Tree Design
![](./static/power_tree.png)

### 2.4. Power Design Rules
- **CPU and AP core power design**
	- Power-stage selection: use a 12-phase power controller with 70 A DrMOS devices. Allocate eight phases to the CPU core and four phases to the AP core.
	- Inductor selection: 70 A TLVR inductors are recommended for the CPU core phases to improve transient performance. Standard 70 A power inductors may be used for the AP core phases.
	- Capacitor selection: use one 470 µF polymer capacitor with ESR = 3 mΩ at the input of each phase to improve transient performance. Total CPU-core decoupling capacitance should exceed 10,000 µF, and total AP-core decoupling capacitance should exceed 5,000 µF. Use as many 22 µF, 0402, X6S MLCCs as practical, placed on the back side of the BGA. Place all other capacitors as close to the chip as possible.

	Power performance is critical. Follow the CRB schematic and PCB design for component selection and implementation.

- **DDR and PCIe power design**
	- The DDR controllers are located on the left and right sides of the chip. Supply VDDQ11_DDR_L and VDDQ11_DDR_R with separate DCDC converters on their respective sides. Place one 22 µF, 0402, X6S MLCC decoupling capacitor behind each power pin.
	- Because of its low current requirement, VAA18_DDR may be supplied to all eight channels by a single LDO.
	- The PCIe interfaces are located on the top and bottom sides of the chip. Supply VP09_PCIe A and VP09_PCIe B from one DCDC converter, VP09_PCIe C and VP09_PCIe D from another, VPH18_PCIe A and VPH18_PCIe B from another, and VPH18_PCIe C and VPH18_PCIe D from another. Place one 22 µF, 0402, X6S MLCC decoupling capacitor behind each power pin.

- **PLL power design**

	PLL rails with the same voltage may be combined and supplied by a DCDC converter. Place one 100 nF, 0402, X6S MLCC decoupling capacitor behind each power pin.

- **AVDD18_IO power design**

	The AVDD18_IO supply may be used with ferrite-bead isolation. Place one 100 nF, 0402, X6S MLCC decoupling capacitor behind each power pin.

- The CPU core power rail should preferably be supplied through both the upper and lower planes. Other power rails must also use planes. Ensure that the current-carrying capacity of each plane meets its maximum current requirement. Refer directly to the CRB design.

### 2.5. Power-Up/Power-Down Sequencing and Control
The V100 CPU has strict power-up sequencing requirements. A CPLD is recommended for sequencing control. Before power-up, assert the `nrst` reset signal low. After the power-good signal for the current rail goes high, wait 1 ms before enabling the next rail. Release `nrst` only after the VDD08_CPU_CORE power-good signal goes high.

![](./static/power_sequencing_control.png)

The V100 CPU also has strict power-down sequencing requirements. It is recommended to use a CPLD to control the sequence. Before power-down, assert the discharge circuit’s enable (EN) signal as specified in the CRB design, and wait 3 seconds for the rails to fully discharge. Then deassert nRST and disable the power rails sequentially in the reverse order of power-up, with a 5 ms interval between consecutive rails.

## 3. Clock System Design
### 3.1. Clock Source Requirements
- **Main reference clock**

	The V100 main reference clock is 25 MHz and uses 1.8 V LVCMOS signaling. Both active and passive crystal oscillators are supported.

	When two V100 devices are interconnected through C2C to form a dual-socket server, they must use a common clock source. One crystal oscillator and one dual-output LVCMOS clock buffer can supply the main reference clock to both V100 devices. Alternatively, follow the CRB clock design and use a clock-generator device to provide main reference clocks for both V100 devices as well as PCIe reference clocks. Routes from the clock buffer or clock generator to the two V100 devices must be length matched.

- **PCIe reference clock**

	The PCIe reference clock frequency is 100 MHz and uses LP-HCSL signaling. RMS phase jitter must be less than 100 fs, and peak-to-peak phase jitter must be less than 1 ps.

	A common-clock (CC) architecture is recommended for RC and EP clocking.

	Because many PCIe reference-clock outputs are required, clock buffers may be used for fanout expansion.

### 3.2. Reference Clock Architecture
![](./static/clk_distribution_diagram.png)

### 3.3. Clock Layout Guidelines

## 4. Interface and Peripheral Design
### 4.1. DDR
The V100 supports RDIMM5 memory modules with a maximum 1DPC data rate of 4800 MT/s.

DDR has demanding signal-integrity requirements. The schematic and PCB layout must closely follow the CRB design. Any PCB routing change must be validated by SI simulation.

Control single-ended impedance to 45 Ω ±10% and differential impedance to 80 Ω ±10%. Match signals within each CA group to within 2.5 ps and within each DQ group to within 5 ps. Use no more than two vias, and back-drill all vias.

Connect a 240 Ω ±1% pull-down resistor to the `REFRES` signal of each channel, placing it as close to the corresponding ball as possible.

#### 4.1.1. Signal Definitions and Connection Table
![](./static/signal_define.png)

#### 4.1.2. RDIMM SPD Address Table
| DIMM Position | HSA Pull-Down Resistance | Address |
|--|--|--|
| A/E | 10 kΩ | 0x50 |
| B/F | 23.2 kΩ | 0x52 |
| C/G | 54.9 kΩ | 0x54 |
| D/H | 127 kΩ | 0x56 |

#### 4.1.3. Recommended DDR Layout Block Diagram
![](./static/recommended_ddr_layout.png)

### 4.2. PCIe
PCIe 5.0 operates at 32 GT/s, corresponding to a Nyquist frequency of 16 GHz. At 16 GHz, total channel loss, including connectors, must remain within the applicable specification, typically no more than 36 dB. PCB trace insertion loss must be less than 7.5 dB. Differential traces must have a continuous reference ground plane. Control differential impedance to 85 Ω ±10%, match each pair to within 0.25 mm (1 ps), match pairs to each other within 5 mm, and use no more than two vias. Back-drill all vias. Impedance discontinuities can cause severe reflections at these data rates; SI simulation of the PCB is therefore required.

Connect a 200 Ω ±1% pull-down resistor to each `RESREF` signal and place it as close to the corresponding ball as possible.

Connect one 220 nF, 0201, low-ESR MLCC in series with each TX lane. When a lane connects to a connector, place the capacitor close to the connector. When it connects to an on-board device, place the capacitor close to the TX source.

![](./static/PCIE.png)

PCIe controller-to-PHY lane mapping:

| Module | Controller | Lane |
|--|--|--|
| PCIe A | X2 | 0, 1 |
| PCIe A | X1 | 2 |
| PCIe A | X1 | 3 |
| PCIe B/C/D | X16 | 0-15 |
| PCIe B/C/D | X8 | 8-15 |
| PCIe B/C/D | X4 | 12-15 |

Notes:
- PCIe A, B, C, and D each have only three controllers.
- Only the X8 controller supports CCIX.

Recommended PCIe application block diagram:

![](./static/PCIE_Block_Diagram.png)

### 4.3. QSPI
- QSPI connects to the BIOS flash. Use a 64 MB flash device in a 16-pin package with a reset function. Reset the BIOS flash whenever the V100 CPU is reset.
- Add one 0-33 Ω series damping resistor to each QSPI signal (D0/1/2/3, CS#, and CLK), placed close to the V100 to control signal impedance.
- Add a 4.7 kΩ pull-up resistor to `QSPI_CS#`.
- Match all QSPI signal traces to within 100 mil and keep total trace length below 6000 mil.

QSPI provides only one CS signal. To support multiple masters, such as BMC BIOS update capability, and multiple slaves, such as primary and backup BIOS devices, use four 4 x 2:1 devices to form a QSPI MUX circuit. A MUX reduces the maximum operating frequency. See the following circuits:

![](./static/BIOS_FALSH.png)
![](./static/BIOS_FALSH02.png)

### 4.4. SPI
- Add one 0-33 Ω series damping resistor to each SPI signal (MISO, MOSI, CS#, and CLK), placed close to the V100 to control signal impedance.
- Add a 4.7 kΩ pull-up resistor to `SPI_CS#`.
- Match all signal traces to within 100 mil and keep total trace length below 20000 mil.

### 4.5. LPC/eSPI
- LPC uses 3.3 V signaling; eSPI uses 1.8 V signaling.
- Add one 0-33 Ω series damping resistor to each signal, placed close to the V100 to control signal impedance.
- Add 4.7 kΩ pull-up resistors to `LPC_LFRAME#`, `RESET#`, and `SEQIRQ#`, and to `eSPI_CS#`, `RST#`, and `ALT#`.
- Match all signal traces to within 100 mil and keep total trace length below 20000 mil.

The connection to an AST2600 BMC is as follows:

| CPU Pin | BMC Pin |
|--|--|
| R_LPC_LAD0 | LAD0/ESPID0 |
| R_ESPI_DATA0 | LAD0/ESPID0 |
| R_LPC_LAD1 | LAD1/ESPID1 |
| R_ESPI_DATA1 | LAD1/ESPID1 |
| R_LPC_LAD2 | LAD2/ESPID2 |
| R_ESPI_DATA2 | LAD2/ESPID2 |
| R_LPC_LAD3 | LAD3/ESPID3 |
| R_ESPI_DATA3 | LAD3/ESPID3 |
| R_LPC_CLK | LCLK/ESPICK |
| R_ESPI_CLK | LCLK/ESPICK |
| R_LPC_LFRAME | LFRAME#/ESPICS# |
| R_ESPI_CS | LFRAME#/ESPICS# |
| R_LPC_SERIRQ | LSIRQ#/ESPIALT# |
| R_ESPI_ALERT | LSIRQ#/ESPIALT# |
| R_LPC_RESET_N | LPCRST#/ESPIRST# |
| R_ESPI_RST | LPCRST#/ESPIRST# |

### 4.6. RGMII
- RGMII uses 3.3 V signaling.
- Add one 0-33 Ω series damping resistor to each RGMII TX signal, placed close to the V100.
- Add one 0-33 Ω series damping resistor to each RGMII RX signal, placed close to the PHY.
- Add a 4.7 kΩ pull-up resistor to `MDIO`.

### 4.7. I3C
- I3C uses 1.8 V signaling, whereas RDIMM5 SPD uses 1.0 V signaling; level shifting is required.
- Add one 0-33 Ω series damping resistor to both I3C SDA and SCL, placed close to the V100.
- Add a 1 kΩ pull-up resistor to both SDA and SCL.
- Protect the CPU I3C signals against back-powering. The VCCP1 supply should use the CPU 1.8 V I/O supply.
- If the BMC I3C interface must also connect to the RDIMM5 SPD, use a MUX device as shown below:

![](./static/I3C.png)

### 4.8. I2C
- I2C uses 3.3 V signaling.
- Add one 0-33 Ω series damping resistor to both I2C SDA and SCL, placed close to the V100.
- Add a 1 kΩ pull-up resistor to both SDA and SCL.

### 4.9. UART
- UART uses 3.3 V signaling.
- Add one 0-33 Ω series damping resistor to both UART TXD and RXD, placed close to the V100.
- Use `R_UART0` as the U-Boot console.

### 4.10. GPIO
All GPIO signals use 3.3 V signaling. Do not drive CPU I/O inputs high while the CPU 3.3 V I/O supply is off.

### 4.11. Boot Mode
`BOOT_SEL0` and `BOOT_SEL1` use 1.8 V I/O levels.

| BOOT_SEL0 | BOOT_SEL1 | Description |
|--|--|--|
| 0 | 0 | RCPU boot; normal BROM/SPI NOR boot |
| 0 | 1 | RCPU boot; SPI XIP boot (EFUSE configuration required) |
| 1 | X | Main CPU boot (EFUSE configuration required) |

### 4.12. Test Mode
Test-mode I/O signals use 1.8 V levels.

0: Normal boot; 1: Test mode

## 5. C2C Design
Two V100 devices can be interconnected through CCIX to form a dual-socket server. The interconnect signals are as follows:

| CPU0 | Direction | CPU1 | Description |
|--|--|--|--|
| PCIe D_TX[8:15]_DP/N | -> | PCIe C_RX[8:15]_DP/N | High-speed communication |
| PCIe D_RX[8:15]_DP/N | <- | PCIe C_TX[8:15]_DP/N | High-speed communication |
| REFCLK | <-> CLK BUF <-> | REFCLK | High-speed communication |
| R_SMBUS1_SDA | <-> | R_SMBUS1_SDA | Low-speed communication |
| R_SMBUS1_SCL | -> | R_SMBUS1_SCL | Low-speed communication |
| JTAG_TCLK | <-> JTAG <-> | JTAG_TCLK | Daisy-chain connection |
| JTAG_TMS | <-> JTAG <-> | JTAG_TMS | Daisy-chain connection |
| JTAG_NRST | <-> JTAG <-> | JTAG_NRST | Daisy-chain connection |
| JTAG_TRST | <-> JTAG <-> | JTAG_TRST | Daisy-chain connection |
| JTAG_TDI | <-> JTAG | | Daisy-chain connection |
| JTAG_TDO | -> | JTAG_TDI | Daisy-chain connection |
| | JTAG <- | JTAG_TDO | Daisy-chain connection |
| R_DIE_RAS_MEIP | <- | R_DIE_RAS_MEIP | RAS interrupt |
| R_DIE_WAKE_SEIP | <- | R_DIE_WAKE_SEIP | Low-power wake-up interrupt |
| R_STM_SNAPSHORT | -> | R_STM_SNAPSHORT | Time synchronization |
| A_HALT_OUT | -> | A_HALT_IN | |
| A_HALT_IN | <- | A_HALT_OUT | |
| A_RESUME_OUT | -> | A_RESUME_IN | |
| A_RESUME_IN | <- | A_RESUME_OUT | |
| MULTI_CHIP_MODE | <- pull-up; pull-up -> | MULTI_CHIP_MODE | 0: single-chip; 1: multi-chip |
| MULTI_CHIP_ID | <- pull-down; pull-up -> | MULTI_CHIP_ID | 0: master; 1: slave |

Add one 220 nF, 0201, low-ESR MLCC AC-coupling capacitor to each PCIe signal and place it close to the TX end. Use no more than two vias per trace, and keep PCB trace loss below 15 dB.

Connect CPU0 and CPU1 in a JTAG daisy-chain configuration.

## 6. PCB Design Guidelines
This section provides PCB design guidance for the V100 CPU. It is intended to provide practical routing solutions that ensure signal and power integrity.

Designs that follow this guide have been validated by InnoSpace. If a design deviates materially from this guide, representative simulations must be performed to verify compliance with timing, SI, and PI requirements.

### 6.1. Laminate
V100 PCIe supports data rates up to 32GT/s. High-speed laminate is therefore recommended. Use simulation to determine whether the selected laminate meets the design requirements.

For mid-loss laminate transmission-line loss simulation, use the following parameters: Dk 3.8 and Df 0.013 (at 1 GHz).

For low-loss laminate transmission-line loss simulation, use the following parameters: Dk 3.5 and Df 0.007 (at 1 GHz).

For ultra-low-loss laminate transmission-line loss simulation, use the following parameters: Dk 3.4 and Df 0.004 (at 1 GHz).

Reference trace-loss values per inch for different laminate classes are listed below:

| Type | 4 GHz | 8 GHz | 12.89 GHz | 16 GHz |
|--|--|--|--|--|
| Mid-loss stripline | 0.65 | 1.16 | 1.74 | 2.10 |
| Mid-loss microstrip | 0.69 | 1.27 | 1.93 | 2.32 |
| Low-loss stripline | 0.50 | 0.85 | 1.25 | 1.49 |
| Low-loss microstrip | 0.58 | 1.05 | 1.58 | 1.89 |
| Ultra-low-loss stripline | 0.35 | 0.58 | 0.83 | 0.96 |
| Ultra-low-loss microstrip | 0.55 | 0.99 | 1.48 | 1.78 |

Note: The loss values in this table are for reference only. Different stackups using the same laminate can produce different losses. Simulation results and manufacturer feedback take precedence. **ITEQ IT-968G laminate, or a material of equivalent or higher performance, is recommended for PCB design.**

### 6.2. Copper Foil
The electrical conductivity of copper under normal conditions is 5.0e7 S/m. Due to the skin effect, copper surface roughness affects insertion loss at high frequencies. Stripline designs may use reverse-treated foil (RTF or RTF2), very-low-profile foil (VLP), or ultra-low-profile foil (HVLP or HVLP2) to improve high-frequency signal-loss performance.

### 6.3. Stackup and Impedance
The following stackup is recommended for ITEQ IT-968G laminate with a board thickness of 2.36 mm:

![](./static/PCB_stackup_impedance_plan.png)

### 6.4. Minimum System Design
#### 6.4.1. Subsystem Placement
The subsystem comprising the CPU, DIMMs, DrMOS devices, and related components should closely follow the EVB design. The recommended placement is shown below:

![](./static/subsystem_layout.png)

#### 6.4.2. DDR5 Memory Layout and Routing Recommendations
##### 6.4.2.1. Memory Placement
The V100 has eight DDR5 channels arranged symmetrically on the two sides of the chip, with four channels on each side. One recommended DDR channel placement is shown below:

![](./static/DIMM_layout.png)

##### 6.4.2.2. Memory Routing Recommendations
1. Stripline routing is preferred for DDR5 memory. Microstrip routing has higher crosstalk than stripline routing. Where microstrip routing is unavoidable, route the outermost CPU slice to the closest DIMM first to minimize the microstrip length and eliminate one breakout via.

	 ![](./static/DIMM_microstrip_routing_diagram.png)

2. Route all signals in the same slice on the same layer.

3. Apply the following reference-path rules to DDR5 DQ and CA signals:
	 - Keep the reference plane continuous. Maintain a minimum distance of 2W from the edge of the reference plane, and do not cross plane boundaries.
	 - Microstrip traces must reference a ground plane.
	 - For striplines, the nearer reference layer must be ground. The farther reference layer should also preferably be ground. Memory traces must not reference a power plane carrying high transient current, such as a core power plane.
	 - Provide a dedicated ground via for every ground pin near the DDR5 signals.

4. Data signals in the same slice, as well as address/control signals within the same channel, are length matched inside the package. Board-level routing does not need to account for package routing length.

5. DDR5 routing constraints are complex. Strict adherence to the EVB design is strongly recommended:
	 - Within each data group, match DQ signals to DQS within 20 mil, with DQS routed as the shortest signal.
	 - Within each group, match CA, CLK, and CS signals to within 100 mil; route CLK longer than CS.
	 - Within each DIMM, match DQS and CLK to within ±120 mil.
	 - Match the positive and negative traces of each differential pair to within 2 mil.

6. The recommended center-to-center spacing between two DIMMs is 7.54 mm. Ensure that the mechanical structures of the memory modules do not interfere with each other.

7. SMT memory connector pads have narrow pitch. Neck-down routing may be used when surface-layer traces pass through the SMT connector area. To preserve signal quality, place signal-layer transition vias and ground vias on the same side, or place ground vias on both sides.

	 ![](./static/neck_down_routing.png)

8. DDR5 SMT connector pads have lower impedance than the traces. To control impedance at the pads, clear the adjacent reference ground plane so that the pads reference a ground plane on another layer, thereby improving impedance continuity. Determine the clearance stackup and dimensions from simulation. Memory traces on the layer adjacent to the clearance must not enter the cleared plane area.

	 ![](./static/DIMM_connector_SMT_pad_cutout.png)

9. To reduce crosstalk and improve signal integrity, non-breakout routing must maintain a spacing of S >= Max(3W, 3H), where W is trace width, S is edge-to-edge trace spacing, and H is the distance from the trace to its nearest reference plane. Relax this requirement only when it cannot be met.

10. Minimize total trace length while maintaining impedance consistency. Memory routing impedance requirements are:
		- Single-ended impedance: 45 Ω ±10%
		- Differential impedance: 80 Ω ±10%

11. Back-drill vias to maintain impedance continuity. Determine the vias to be back-drilled and the back-drill depth according to the design.

#### 6.4.3. Power Placement and Routing Recommendations
1. Supply VDD08_CPU_CORE with eight DrMOS phases in a 5+3 configuration, placed above and below the V100 chip.

2. Supply VDD08_AP with four DrMOS phases, placed on both sides of the five-phase VDD08_CPU_CORE DrMOS group.
3. Supply other V100 functional blocks, such as PCIe and DDR, with POL converters placed at the four corners of the V100 chip.
4. Place all V100 power-filter capacitors strictly according to the EVB design.

![](./static/power_layout_diagram.png)

![](./static/V100_Power_Filter_Capacitor_Layout.png)

![](./static/EVB_Power.png)

### 6.5. PCIe Routing Requirements
1. Differential data-signal impedance: 85 Ω ±10%.
2. Differential clock-signal impedance: 85 Ω ±10%.
3. Match differential clock and data pairs to within 2 mil. Use the routing approach shown below. Differential data pairs must also meet dynamic length-matching requirements: over every 600 mil, the length difference between positive and negative traces must not exceed 25 mil.

![](./static/Differential_Pair_Length-Matching_Requirements.png)

4. Strict impedance control is not required in chip breakout routing, but breakout traces should be as short as possible and must retain a continuous reference plane.

![](./static/Fanout_Diagram_Chip.png)

5. After breakout, transition all differential signals to inner-layer routing as soon as possible. Route TX and RX on separate layers. If this is not possible, provide at least 9H spacing in non-breakout stripline routing.
6. Back-drill differential vias to control stub length and maintain impedance continuity. Determine which vias require back-drilling and the back-drill depth through simulation.
7. Control the impedance of AC-coupling capacitor pads based on simulation results.

![](./static/Impedance_Control.png)

8. Control the impedance of connector pads based on simulation results.

![](./static/Connector_Pad_Impedance_Control.png)

9. Place AC-coupling capacitors between the PCIe transmitter and receiver, preferably near the transmitter. If the link includes a connector, place the capacitors close to the connector. A 0201 package is recommended.
10. To reduce crosstalk and improve signal integrity, maintain the following spacing between differential pairs in the same group outside breakout regions: microstrip S >= 11H; stripline S >= 5H. Here, S is edge-to-edge spacing and H is the distance to the nearest reference plane. Relax this requirement only when necessary.
11. During PCIe differential-pair breakout, do not route between the two vias of another differential pair.
12. PCIe traces must have a continuous ground-plane reference and must not cross plane boundaries. Adjacent layers must not be power planes, high-speed signal layers, or similar layers.
13. Add return-path ground vias beside every PCIe layer-transition via. Confirm the exact spacing through simulation.
14. When fanning out from connector pads on a PCIe link, account for connector pin-bend direction to avoid creating an excessively long stub.
15. Total PCIe link loss must comply with the PCIe 5.0 specification and must not exceed 36 dB at 16 GHz. The V100 chip contributes 9 dB at 16 GHz.
16. For long traces, account for PCB glass-weave effects. Routing at 10 degrees is recommended.

![](./static/10°_Routing_Diagram.png)

### 6.6. C2C Signal Routing Requirements
The V100 supports two-chip interconnection. The C2C interface is a direct chip-to-chip interconnect unit that provides high-performance processor interconnection.

When interconnecting two V100 devices, add AC-coupling capacitors to the link. Insertion loss across the link between the two CPUs must not exceed 18 dB at 16 GHz. With IT-968G laminate, the recommended trace length is no more than 11 inches.

The C2C interface reuses PCIe signals. Apply the PCIe routing requirements in the preceding section.

### 6.7. Low-Speed Signal Routing Requirements
#### 6.7.1. QSPI
|||
|--|--|
| Trace impedance | 50 Ω ±10% |
| Data-to-clock length matching | <100 mil |
| Trace length | <6000 mil |
| Spacing between QSPI signal traces | >3W (W is trace width) |
| Spacing between QSPI and other signal traces | >3W (W is trace width) |
| Layer-transition vias | Preferably no more than 2 |

#### 6.7.2. eSPI
|||
|--|--|
| Trace impedance | 50 Ω ±10% |
| Data-to-clock length matching | <100 mil |
| Trace length | <20000 mil |
| Spacing between eSPI signal traces | >3W (W is trace width) |
| Spacing between eSPI and other signal traces | >3W (W is trace width) |
| Layer-transition vias | Preferably no more than 2 |

#### 6.7.3. LPC
|||
|--|--|
| Trace impedance | 50 Ω ±10% |
| Data-to-clock length matching | <100 mil |
| Trace length | <20000 mil |
| Spacing between LPC signal traces | >3W (W is trace width) |
| Spacing between LPC and other signal traces | >3W (W is trace width) |
| Layer-transition vias | Preferably no more than 2 |

#### 6.7.4. RGMII
|||
|--|--|
| Trace impedance | 50 Ω ±10% |
| Data-to-clock length matching | <150 mil |
| Trace length | <6000 mil |
| Spacing between RGMII signal traces | >3W (W is trace width) |
| Spacing between RGMII and other signal traces | >3W (W is trace width) |
| Layer-transition vias | Preferably no more than 2 |

## 7. Thermal Design Guidelines
### 7.1. Thermal Parameters
- Junction-to-board thermal resistance (θJB): 1.2°C/W
- Junction-to-case thermal resistance (θJC): 0.01°C/W
- Maximum junction temperature (Tj_max): 125°C

### 7.2. Cooling Solution Recommendations
Follow the CRB cooling solution.

Recommended solution: a 300 W air-cooled heatsink with six 6056 fans operating at more than 20,000 r/min.

## 8. Manufacturing and Test Considerations
### 8.1. Design for Manufacturing
- Programming and debug interface: provide a standard JTAG interface and its specified connection scheme.
- Test points: provide test points for critical power rails, reset, clocks, and boot-mode configuration pins.
- Silkscreen identification: clearly label power test points and interfaces.