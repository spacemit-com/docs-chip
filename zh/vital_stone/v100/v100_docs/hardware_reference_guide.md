---
title: V100 硬件参考指南
sidebar_position: 4
---

# V100 硬件参考指南

## 1. 系统概述
### 1.1. 芯片功能框图
![](./static/block%20diagram.png)

### 1.2. 参考设计板框图
![](./static/reference_design_board.png)

## 2. 电源架构与设计
### 2.1. 电源域划分
|Module|	Power|	工作电压 Min (V)|	工作电压 Typ (V)|	工作电压 Max (V)|	纹波要求 (mV)|	最大电流 (A)|	上电顺序|	备注|
|--|--|--|--|--|--|--|--|--|
|CPU core|	VDD_CPU|	0.76|	0.8|	0.84|	24|	192|	6|	2.0GHz|
|CPU core|	VDD_CPU|	0.95|	1|	1.05|	30|	192|	6|	2.4GHz|
|AP core|	VDD_AP|	0.76|	0.8|	0.84|	40|	100|	1|	|
|DDR|	VAA18_DDR_R|	1.71|	1.8|	1.89|	36|	0.05|	4|	R:CH-ABCD L: CH-EFGH|
|DDR|	VAA18_DDR_L|	1.71|	1.8|	1.89|	36|	0.05|	4|	R:CH-ABCD L: CH-EFGH|
|DDR|	VDDQ11_DDR_R|	1.06|	1.1|	1.17|	30|	4|	4|	R:CH-ABCD L: CH-EFGH|
|DDR|	VDDQ11_DDR_L|	1.06|	1.1|	1.17|	30|	4|	4|	R:CH-ABCD L: CH-EFGH|
|DDR|	VDD08_DDRPLL_A/B/C/D(4个)|	0.76|	0.8|	0.84|	24|	0.1|	5|	R:CH-ABCD L: CH-EFGH|
|DDR|	VDD08_DDRPLL_E/F/G/H(4个)|	0.76|	0.8|	0.84|	24|	0.1|	5|	R:CH-ABCD L: CH-EFGH|
|DDR|	AVDD18_DDRPLL_A/B/C/D(4个)|	1.71|	1.8|	1.89|	40|	0.05|	5|	R:CH-ABCD L: CH-EFGH|
|DDR|	AVDD18_DDRPLL_E/F/G/H(4个)|	1.71|	1.8|	1.89|	40|	0.05|	5|	R:CH-ABCD L: CH-EFGH|
|PCIe|	VP09_PCIe A|	0.875|	0.9|	0.95|	36|	1.45|	4|	|
|PCIe|	VP09_PCIe B|	0.875|	0.9|	0.95|	36|	5.8|	4|	|
|PCIe|	VP09_PCIe C|	0.875|	0.9|	0.95|	36|	5.8|	4|	|
|PCIe|	VP09_PCIe D|	0.875|	0.9|	0.95|	36|	5.8|	4|	|
|PCIe|	VPH18_PCIe A|	1.71|	1.8|	1.89|	40|	0.5|	4|	|
|PCIe|	VPH18_PCIe B|	1.71|	1.8|	1.89|	40|	2|	4|	|
|PCIe|	VPH18_PCIe C|	1.71|	1.8|	1.89|	40|	2|	4|	|
|PCIe|	VPH18_PCIe D|	1.71|	1.8|	1.89|	40|	2|	4|	|
|PLL|	VDD08_PLL|	0.76|	0.8|	0.84|	24|	0.5|	5|	|
|PLL|	AVDD18_PLL|	1.71|	1.8|	1.89|	40|	0.25|	5|	|
|IO|	VDDIO18_AP|	1.71|	1.8|	1.89|	50|	2|	2|	|
|IO|	AVDD18_PVT|	1.71|	1.8|	1.89|	50|	0.05|	2|	|
|IO|	AVDD18_EFUSE|	1.71|	1.8|	1.89|	50|	0.1|	2|	|
|IO|	VDDIO33_AP|	3.15|	3.3|	3.45|	100|	0.5|	3|	|

### 2.2. 板级电源合并
同一电压域且上电时序相同的电源，在满足电源完整性要求的前提下可以合并供电。推荐合并方式如下：

- VAA18_DDR_R 和 VAA18_DDR_L 合并供电

- VDD08_DDRPLL_A/B/C/D/E/F/G/H 和 VDD08_PLL 合并供电
- AVDD18_DDRPLL_A/B/C/D/E/F/G/H 和 AVDD18_PLL 合并供电
- VDDIO18_AP、AVDD18_PVT 和 AVDD18_EFUSE 合并供电
- VP09_PCIe A 和 VP09_PCIe B 合并供电
- VP09_PCIe C 和 VP09_PCIe D 合并供电
- VPH18_PCIe A 和 VPH18_PCIe B 合并供电
- VPH18_PCIe C 和 VPH18_PCIe D 合并供电

### 2.3. 电源树设计
![](./static/power_tree.png)

### 2.4. 电源设计规则
- **CPU 和 AP core 电源设计**
  - 电源选型：12 相电源控制器 + 70A DrMOS，其中 8 相给 CPU core 供电，4 相给 AP core 供电。
  - 电感选型：CPU core 的相电推荐采用 70A TLVR 电感（瞬态性能更好），AP core 的相电可采用普通 70A 功率电感。
  - 电容选型：每相输入电容使用 1 颗 470µF、ESR = 3mΩ 的聚合物电容，以增强瞬态性能；CPU core 总去耦电容应大于 10000µF，AP core 总去耦电容应大于 5000µF，推荐尽可能多地使用 22µF 0402 X6S MLCC，放置在 BGA 的背面；其它电容尽量靠近芯片放置。 

  电源性能至关重要，建议完全参考 CRB 原理图和 PCB 进行选型和设计。
- **DDR 电源和 PCIe 电源设计**
  - 由于 DDR CTRL 排布在芯片的左右两侧，VDDQ11_DDR_L/R 推荐两侧分别使用 DCDC 供电。每个引脚背面使用 1 颗 22µF 0402 X6S MLCC 去耦电容。

  - VAA18_DDR 由于电流很小，可以使用 1 个 LDO 给 8 个通道合并供电。
  - 由于 PCIe 排布在芯片的上下两侧，VP09_PCIe A 和 VP09_PCIe B 合并使用 DCDC 供电，VP09_PCIe C 和 VP09_PCIe D 合并使用 DCDC 供电，VPH18_PCIe A 和 VPH18_PCIe B 合并使用 DCDC 供电，VPH18_PCIe C 和 VPH18_PCIe D 合并使用 DCDC 供电。每个引脚背面使用 1 颗 22µF 0402 X6S MLCC 去耦电容。

- **PLL 电源设计**
 
  相同电压的 PLL 电源可以合并使用 DCDC 供电，每个引脚背面使用 1 颗 100nF 0402 X6S MLCC 去耦电容。

- **AVDD18_IO 电源设计** 

  可以使用 AVDD18_IO 的电源，使用磁珠隔离。每个引脚背面使用 1 颗 100nF 0402 X6S MLCC 去耦电容。

- CPU core 电源通道推荐采用上下平面同时供电，其它电源也需要平面供电，请确保平面载流量满足最大电流需求，推荐直接参考 CRB。

### 2.5. 上电/下电时序与控制
V100 CPU 有严格的上电时序要求，推荐使用 CPLD 器件控制。上电前，先拉低 nrst 复位信号；当前电源的 power good 拉高后延时 1ms，再打开下一级电源的 EN；当 VDD08_CPU_CORE 电源的 power good 拉高后，再释放 nrst 复位信号。


![](./static/power_sequencing_control.png)

V100 CPU 有严格的下电时序要求，推荐使用 CPLD 器件控制。下电前先拉高放电电路（可参考 CRB 设计）的 EN，等待 3s 至完全放电，再拉低 nrst 复位信号；然后按照与上电时序相反的顺序，以 5ms 的间隔逐步关闭各通道电源。


## 3. 时钟系统设计
### 3.1. 时钟源要求
- **主参考时钟**

  V100 的主参考时钟频率为 25MHz，LVCMOS 1.8V 电平，支持有源和无源晶振。

  当 2 颗 V100 通过 C2C 组成双路服务器时，需要确保时钟同源，因此可以使用 1 颗晶振 + 1 颗双路 LVCMOS 时钟 BUF 给 2 颗 V100 提供主参考时钟；也可以参考 CRB 的时钟设计，采用 1 颗 clockGEN 芯片，在给 2 颗 V100 提供主参考时钟的同时，也给 PCIe 提供参考时钟。CLK BUF 或 CLK GEN 到两个 V100 的走线需要等长。

- PCIe 参考时钟
  PCIe 参考时钟的频率是 100MHz，电平类型为 LP-HCSL，RMS phase jitter < 100fs，peak-to-peak phase jitter < 1ps。

  RC 和 EP 的时钟架构推荐采用 CC 架构。

  由于 PCIe 参考时钟需要很多路，可以使用 CLK BUF 扩展。

### 3.2. 参考时钟架构
![](./static/clk_distribution_diagram.png)

### 3.3. 时钟布局指南

## 4. 接口与外设设计
### 4.1. DDR
V100 支持 RDIMM5 类型的内存条，1DPC 最高速率 4800 MT/s。

DDR 对 SI 的要求非常高，因此原理图和 PCB 设计需要严格参照 CRB，如果需调整 PCB 走线，必须通过 SI 仿真。

单端阻抗控制在 45Ω ±10%，差分阻抗控制在 80Ω ±10%，CA 组内等长 ≤ 2.5 ps，DQ 组内等长 ≤ 5 ps，过孔数量 ≤2 个，过孔需做背钻。

每个通道的 REFRES 需要各自连接 1 个 240Ω ±1% 的下拉电阻，并且尽量靠近 ball 摆放。

#### 4.1.1. 信号定义和连接方式表
![](./static/signal_define.png)

#### 4.1.2. RDIMM SPD地址表
|DIMM 位号	|HSA 下拉阻值	|地址|
|--|--|--|
|A/E|	10kΩ|	0x50|
|B/F|	23.2kΩ|	0x52|
|C/G|	54.9kΩ|	0x54|
|D/H|	127kΩ|	0x56|

#### 4.1.3. 推荐DDR布局框图
![](./static/recommended_ddr_layout.png)

### 4.2. PCIe 
PCIe 5.0 信号速率达到 32 GT/s，其奈奎斯特频率为 16 GHz。在 16 GHz 下，总信道损耗（含连接器）必须严格控制在规范内（通常 36 dB 以内）。PCB 上的走线插损要求 < 7.5 dB，差分信号线必须要有完整的参考地平面，差分阻抗控制在 85 Ω ±10%，对内等长 ≤ 0.25 mm（1 ps），对间等长 ≤ 5 mm，过孔数量 ≤ 2 个，过孔需做背钻，任何阻抗不连续都会在高速率下引发严重反射。因此 PCB 必须经过 SI 仿真。

每个 RESREF 连接 200Ω ±1% 的下拉电阻，并且尽量靠近 ball 摆放。

每根 TX lane 各接 1 个 220nF 0201 低 ESR 的 MLCC。如果接连接器，则电容靠近连接器端放置；如果接板载芯片，则靠近 TX 端放置。

![](./static/PCIE.png)

PCIe Controller 与 PCIe PHY Lane 的对应关系：

|模块|	控制器|	Lane|
|--|--|--|
|PCIe A|	X2|	0,1|
|PCIe A|X1	|2|
|PCIe A|X1	|3|
|PCIe B/C/D|	X16|	0~15|
|PCIe B/C/D|X8	|8~15|
|PCIe B/C/D|X4 |12~15|

注意：
- PCIe A/B/C/D 均只有 3 个控制器。
- 只有 X8 控制器有 CCIX 功能。

推荐 PCIe 应用框图：

![](./static/PCIE_Block_Diagram.png)

### 4.3. QSPI
- QSPI 用于连接 BIOS Flash，Flash 采用具有复位功能的 16-pin 封装，容量为 64 MB。 复位 V100 CPU时，也要复位 BIOS Flash。

- QSPI 各信号（D0/1/2/3，CS#，CLK）分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放，便于控制信号阻抗。
- QSPI_CS# 需要接 4.7kΩ 上拉电阻。
- QSPI 各信号走线需要做等长 <100mil，且总长度小于 6000mil。
由于 QSPI 只有 1 个 CS，如需支持多主（BMC 升级 BIOS 功能）和多从（主备 BIOS），推荐使用 4 颗 4 × 2 : 1 芯片组成 QSPI MUX 电路（使用 MUX 后，最大频率会降低），如下：


![](./static/BIOS_FALSH.png)
![](./static/BIOS_FALSH02.png)

### 4.4. SPI
- SPI 各信号（MISO、MOSI、CS#、CLK）分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放，便于控制信号阻抗。
- SPI_CS# 需要接 4.7kΩ 上拉电阻。
- 各信号走线需要做等长 100mil，且总长度小于 20000mil。

### 4.5. LPC/eSPI
- 注意 LPC 电平为 3.3V，eSPI 电平为 1.8V。
- 各信号分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放，便于控制信号阻抗。
- LPC_LFRAME#\RESET#\SEQIRQ#，eSPI_CS#\RST#\ALT# 都需要接 4.7kΩ 上拉电阻。
- 各信号走线需要做等长 100mil，且总长度小于 20000mil。
和 AST2600 BMC 的连接方式如下：

|CPU PIN|	BMC PIN|
|--|--|
|R_LPC_LAD0|	LAD0/ESPID0|
|R_ESPI_DATA0|	LAD0/ESPID0|
|R_LPC_LAD1|	LAD1/ESPID1|
|R_ESPI_DATA1|	LAD1/ESPID1|
|R_LPC_LAD2|	LAD2/ESPID2|
|R_ESPI_DATA2|	LAD2/ESPID2|
|R_LPC_LAD3|	LAD3/ESPID3|
|R_ESPI_DATA3|	LAD3/ESPID3|
|R_LPC_CLK|	LCLK/ESPICK|
|R_ESPI_CLK|	LCLK/ESPICK|
|R_LPC_LFRAME|	LFRAME#/ESPICS#|
|R_ESPI_CS|	LFRAME#/ESPICS#|
|R_LPC_SERIRQ|	LSIRQ#/ESPIALT#|
|R_ESPI_ALERT|	LSIRQ#/ESPIALT#|
|R_LPC_RESET_N|	LPCRST#/ESPIRST#|
|R_ESPI_RST|	LPCRST#/ESPIRST#|


### 4.6. RGMII
- 注意 RGMII 的电平为 3.3V。
- RGMII TX 各信号分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放。
- RGMII RX 各信号分别串联一个 0~33 欧姆的阻尼电阻并靠近 PHY 摆放。
- MDIO 需要接 4.7kΩ 上拉电阻。

### 4.7. I3C
- 注意 I3C 的电平为 1.8V，而 RDIMM5 SPD 的电平为 1.0V，因此需要做 level shift。
- I3C 的 SDA 和 SCL 分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放。
- I3C 的 SDA 和 SCL 都需要接 1kΩ 上拉电阻。
- CPU I3C 信号需要注意防倒灌。推荐 VCCP1 的电源采用 CPU 1.8V IO 电源。
- 如果 BMC 的 I3C 也要接 RDIMM5 SPD，建议使用 MUX 芯片，电路如下：

![](./static/I3C.png)

### 4.8. I2C
- 注意 I2C 电平为 3.3V。
- I2C 的 SDA 和 SCL 分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放。
- I2C 的 SDA 和 SCL 都需要接 1kΩ 上拉电阻。

### 4.9. UART
- 注意 UART 电平为 3.3V。
- UART 的 TXD 和 RXD 分别串联一个 0~33 欧姆的阻尼电阻并靠近 V100 摆放。
- R_UART0 作为 U-Boot 打印口。

### 4.10. GPIO
GPIO 的电平均为 3.3V，CPU 3.3V IO 未上电时，请不要往 CPU IO 输入高电平。

### 4.11. Boot Mode
BOOT_SEL0 和 BOOT_SEL1 的 IO 电平为 1.8 V。

|BOOT_SEL0	|BOOT_SEL1	|描述|
|--|--|--|
|0|	0	|RCPU 启动，BROM/SPI NOR 正常启动|
|0	|1	|RCPU 启动，SPI XIP 启动（需配置 EFUSE）|
|1	|X	|主 CPU 启动 (需配置 EFUSE)|

### 4.12. Test Mode
Test mode 的 IO 电平为 1.8V。

0：正常启动； 1：测试模式

## 5. C2C 设计
两颗 V100 可以通过 CCIX 互联，组成双路服务器，互联信号如下：

|CPU0|	传输方向|	CPU1|	说明|
|--|--|--|--|
|PCIe D_TX[8:15]_DP/N|	–> |	PCIe C_RX[8:15]_DP/N|	高速通信|
|PCIe D_RX[8:15]_DP/N|	<– |	PCIe C_TX[8:15]_DP/N|	高速通信|
|REFCLK|	<— CLK BUF —> |	REFCLK|	高速通信|
|R_SMBUS1_SDA|	<—> |	R_SMBUS1_SDA|	低速通信|
|R_SMBUS1_SCL|	–> |	R_SMBUS1_SCL|	低速通信|
|JTAG_TCLK|	<— JTAG —> |	JTAG_TCLK|	菊花链|
|JTAG_TMS|	<— JTAG —> |	JTAG_TMS|	菊花链|
|JTAG_NRST|	<— JTAG —> |	JTAG_NRST|	菊花链|
|JTAG_TRST|	<— JTAG —> |	JTAG_TRST|	菊花链|
|JTAG_TDI|	<— JTAG|	|	菊花链|
|JTAG_TDO|	–> |	JTAG_TDI|	菊花链|
||	JTAG<–|	JTAG_TDO|	菊花链|
|R_DIE_RAS_MEIP|	<– |	R_DIE_RAS_MEIP|	RAS 中断|
|R_DIE_WAKE_SEIP|	<– |	R_DIE_WAKE_SEIP|	低功耗唤醒中断|
|R_STM_SNAPSHORT|	–>|	R_STM_SNAPSHORT|	时间同步|
|A_HALT_OUT|	–>|	A_HALT_IN|	|
|A_HALT_IN|	<–|	A_HALT_OUT|	|
|A_RESUME_OUT|	–>|	A_RESUME_IN|	|
|A_RESUME_IN|	<–|	A_RESUME_OUT|	|
|MULTI_CHIP_MODE|	<– 上拉;上拉 –>|	MULTI_CHIP_MODE|	0：单芯；1：多芯|
|MULTI_CHIP_ID|	<– 下拉;上拉 –>|	MULTI_CHIP_ID|	0：主；1：从|


注意 PCIe 信号线需要各接 1 个 220nF 0201 低 ESR 的 MLCC AC 耦合电容，分别靠近 TX 端放置，过孔数量 ≤ 2 个，PCB 板线损 < 15 dB。

JTAG 采用菊花链形式连接 CPU0 和 CPU1。

## 6. PCB设计指南

本节为 V100 CPU PCB 设计提供参考，旨在提供切实可行的布线方案，确保 PCB 的信号完整性和电源完整性。

按照本指南进行设计的方案，已由进迭时空完成相关验证。若设计方案明显偏离本指南，必须基于代表性数据进行模拟，以确保满足时序、SI 和 PI 要求。


### 6.1. 板材
V100 PCIe 最高可支持速率为 32 GT/s，因此板材建议选择高速板材，具体可通过仿真来确定板材是否满足设计要求；

Mid-loss 板材传输线损耗仿真建议使用以下参数：Dk 3.8 Df 0.013（@ 1 GHz）；

Low-loss 板材传输线损耗仿真建议使用以下参数：Dk 3.5，Df 0.007（@ 1 GHz）；

Ultra-low-loss 板材传输线损耗仿真建议使用以下参数：Dk 3.4，Df 0.004（@ 1 GHz）；

不同等级板材每英寸走线损耗（dB）可参考下表：

|Type|	4 GHz|	8 GHz|	12.89 GHz|	16 GHz|
|--|--|--|--|--|
|Mid-loss Stripline|	0.65|	1.16|	1.74|	2.10|
|Mid-loss Microstrip|	0.69|	1.27|	1.93|	2.32|
|Low-loss Stripline|	0.50|	0.85|	1.25|	1.49|
|Low-loss Microstrip|	0.58|	1.05|	1.58|	1.89|
|Ultra-low-loss Stripline|	0.35|	0.58|	0.83|	0.96|
|Ultra-low-loss Microstrip|	0.55|	0.99|	1.48|	1.78|

注：表内损耗值仅做参考，相同板材不同叠层方式也会影响损耗，具体以仿真结果和厂家反馈为准；**推荐使用联茂 IT-968G 或同等级及以上板材进行 PCB 设计**。

### 6.2. 铜箔
铜在正常条件下的电导率为 5.0e7 S/m。由于趋肤效应，铜表面粗糙度会影响高频下的插入损耗。带状线可以使用翻转轮廓铜箔（RTF、RTF2）、极低轮廓铜箔（VLP）或超极低轮廓铜箔（HVLP、HVLP2）等不同粗糙度铜箔来改善信号损耗性能。
### 6.3. 叠层及阻抗
以下为推荐叠层方案：（使用联茂 IT-968G 板材，板厚 2.36 mm）
![](./static/PCB_stackup_impedance_plan.png)

### 6.4. 最小系统设计
#### 6.4.1. 小系统布局
CPU DIMM DrMOS 等组成的小系统布局建议严格参考 EVB 设计，位置示意图如下：

![](./static/subsystem_layout.png)

#### 6.4.2. DDR5 内存布局布线建议
##### 6.4.2.1. 内存布局
V100 芯片 8 个 DDR5 通道对称分布在芯片两侧，左右各 4 个通道，根据内存通道分布推荐一种 DDR 通道布局方式如下图所示：
![](./static/DIMM_layout.png)

##### 6.4.2.2. 内存布线建议
1. 内存 DDR5 走线优先推荐带状线。微带线串扰比带状线串扰大，如果内存走线有微带线，推荐 CPU 最外侧的 Slice 优先在最靠近 CPU 的 DIMM 出线，使微带线尽量短，且减少了一个扇出的过孔；

   ![](./static/DIMM_microstrip_routing_diagram.png)

2. 同一个 Slice 的信号在同层布线；

3. 参考路径推荐，DDR5 DQ 和 CA 信号都遵循以下参考路径的规则：
   - 需保证参考平面完整，走线距参考平面边缘至少有 2W 的距离，不允许跨越平面；
   - 微带线必须参考地平面；
   - 带状线距离较近的参考层必须是地平面，较远的参考层优先考虑参考地平面，内存走线一定不能参考有很大瞬态电流的电源平面，比如 core 电源；
   - 所有 DDR5 信号附近每一个地引脚都需要有专用的地孔；

4. 同一个 Slice 的数据信号及通道内地址/控制信号在封装内部已做等长，板级走线不需要考虑封装内部走线长度；

5. 内存信号走线约束规则如下：DDR5 走线规则相对复杂，强烈建议完全参考 EVB 设计；
   - 同一组数据信号内的 DQ 信号相对 DQS 等长约束为 20mil，且 DQS 需最短；
   - 同组 CA/CLK/CS 信号等长约束为 100mil，且 CLK 走线长度需大于 CS 信号；
   - 同一条 DIMM 中 DQS 与 CLK 的等长约束为 ±120mil；
   - 差分对对内等长约束为 2mil；

6. 两 DIMM 之间的中心距离推荐值为 7.54mm，要注意内存条的机械结构不要互相干涉；

7. 内存条 SMT 连接器焊盘之间间距较小，表层走线穿越 SMT 连接器时可以使用 Neck mode；为保证信号质量，信号换层的过孔与地孔最好打在同一侧，或者两侧都打地孔；

   ![](./static/neck_down_routing.png)

8. DDR5 SMT 连接器焊盘相比走线阻抗较低，需要控制焊盘处阻抗，推荐将焊盘相邻参考地平面进行挖空处理让焊盘参考其他层地平面，增加阻抗连续性，实际挖空叠层和尺寸请根据实际仿真情况调整；掏空平面相邻层内存走线切勿进入平面掏空区域；

   ![](./static/DIMM_connector_SMT_pad_cutout.png)

9. 为减少串扰影响，提高信号完整性，保证信号质量，在非扇出部分走线需满足以下要求：走线间距 S ≥ Max（3W，3H），其中 W 为线宽，S 为线边缘间距，H 为走线距离最近参考平面的距离；如实在无法满足，可适当放宽要求；

10. 尽可能减小走线总长度，并保证阻抗一致性，内存走线的阻抗要求：
  - 单端信号阻抗 45Ω ±10%
  - 差分信号阻抗 80Ω ±10%

11. 为保证阻抗连续性，需对过孔进行背钻，具体哪些孔做背钻，背钻深度多少需要根据设计情况调整；

#### 6.4.3. 电源布局布线建议
1. VDD08_CPU_CORE 电源采用 8 相 DrMOS 供电，电源以 5+3 方式，分别布局于 V100 芯片上下位置；

2. VDD08_AP 电源采用 4 相 DrMOS 供电，布局在 VDD08_CPU_CORE （5 相 DrMOS）两侧；

3. V100 芯片其他功能模块如 PCIe / DDR 等采用 POL 电源供电，相关电源模块布局在 V100 芯片 4 角位置；

4. V100 芯片各电源滤波电容位置需严格参考 EVB 进行摆放；

![](./static/power_layout_diagram.png)

![](./static/V100_Power_Filter_Capacitor_Layout.png)

![](./static/EVB_Power.png)

### 6.5. PCIe 布线要求
1. 差分数据信号阻抗：85Ω ±10% 

2. 差分时钟信号阻抗：85Ω ±10%

3. 差分时钟、数据信号需要做对内等长，约束为 2mil，绕线方式参考下图；同时差分数据信号需要控制动态等长，每 600mil 差分正/负信号线长差值不允许超过 25mil；

![](./static/Differential_Pair_Length-Matching_Requirements.png)

4. 芯片扇出部分走线阻抗不做严格控制，但建议尽量缩短扇出部分的走线长度，同时确保参考平面完整；

![](./static/Fanout_Diagram_Chip.png)

5. 所有差分信号建议扇出后尽快换入内层走线；TX/RX 分层布线，如无法满足，非扇出区域需拉开间距至 9H 以上（带状线）；

6. 为保证阻抗连续性，需对差分过孔进行背钻控制 STUB 长度，具体哪些孔做背钻，背钻深度多少需要根据设计情况仿真后进行调整；

7. 耦合电容焊盘需要做阻抗控制，建议根据设计情况仿真后进行调整；

![](./static/Impedance_Control.png)

8. 连接器的焊盘需要做阻抗控制，建议根据设计情况仿真后进行调整；

![](./static/Connector_Pad_Impedance_Control.png)

9. PCIe 需要在发送端和接收端之间放置耦合电容，建议将耦合电容放在发送端附近，如链路上有连接器，则建议将电容靠近连接器放置。耦合电容封装建议使用 0201；

10. 为减少串扰影响，提高信号完整性，保证信号质量，同组差分信号在非扇出部分走线需满足以下间距要求：微带线：S ≥ 11H，带状线：S ≥ 5H，S 为线边缘间距，H 为走线距离最近参考平面的距离；如实在无法满足，可适当放宽要求；

11. PCIe 差分信号扇出时，不允许从另一对差分线的两个过孔中穿过；

12. PCIe 走线需要有完整的地平面参考，不能跨平面。相邻层不能为电源平面、高速信号层等；

13. 所有 PCIe 走线换层过孔旁需增加回流地孔，具体间距可根据仿真结果确认；

14. PCIe 链路上连接器焊盘处的走线扇出，需考虑连接器引脚的弯曲方向，避免引入过长的 STUB；

15. PCIe 走线全链路损耗要求参考 PCIe 5.0 规范，全链路插损不允许超过 36 dB @ 16 GHz，其中 V100 芯片损耗为 9 dB @ 16 GHz；

16. 长距离走线时需关注板材玻纤效应的影响，因此建议使用 10° 走线；

![](./static/10°_Routing_Diagram.png)

### 6.6. C2C 信号布线要求
V100 支持两颗芯片互连，C2C 接口是芯片的直连接口单元，用于提供高性能微处理器的片间互连；

两颗 V100 芯片互连时，链路上需增加 AC 耦合电容，链路（两个 CPU 之间）插损不超过 18 dB @ 16 GHz；以 IT-968G 板材为例，走线长度建议不超过 11 inch；

C2C 信号接口复用 PCIe 接口，布线要求参考上章 PCIe 布线要求即可；

### 6.7. 低速信号布线要求
#### 6.7.1. QSPI
|||
|--|--|
|走线阻抗|	50Ω ±10%|
|数据相对时钟信号等长约束|	<100mil|
|走线长度|	<6000mil|
|QSPI 信号线之间间距|	>3W（W 为信号线宽）|
|QSPI 信号与其他信号线之间间距|	>3W（W 为信号线宽）|
|换层过孔数量|	建议不超过 2 个|


#### 6.7.2. eSPI
|||
|--|--|
|走线阻抗|	50Ω ±10%|
|数据相对时钟信号等长约束|	<100mil|
|走线长度|	<20000mil|
|eSPI 信号线之间间距|	>3W（W 为信号线宽）|
|eSPI 信号与其他信号线之间间距|	>3W（W 为信号线宽）|
|换层过孔数量|	建议不超过 2 个|


#### 6.7.3. LPC
|||
|--|--|
|走线阻抗|	50Ω ±10%|
|数据相对时钟信号等长约束|	<100mil|
|走线长度|	<20000mil|
|LPC 信号线之间间距|	>3W（W 为信号线宽）|
|LPC 信号与其他信号线之间间距|	>3W（W 为信号线宽）|
|换层过孔数量|	建议不超过 2 个|


#### 6.7.4. RGMII
|||
|--|--|
|走线阻抗|	50Ω ±10%|
|数据相对时钟信号等长约束|	<150mil|
|走线长度|	<6000mil|
|RGMII 信号线之间间距|	>3W（W 为信号线宽）|
|RGMII 信号与其他信号线之间间距|	>3W（W 为信号线宽）|
|换层过孔数量|	建议不超过 2 个|


## 7. 热设计指南
### 7.1. 热参数
- 结到 PCB 板热阻（θJB）：1.2°C/W
- 结到外壳热阻（θJC）：0.01°C/W
- 最大结温（Tj_max）：125°C

### 7.2. 散热方案建议
推荐参考 CRB 散热方式

300 W 风冷散热器 + 6 × 6056 风扇（转速 > 20000 r/min） 


## 8. 生产与测试考虑
### 8.1. 生产设计
- 烧录/调试接口：保留标准的 JTAG 接口及其连接方式。 
- 测试点：为关键电源、复位、时钟、启动模式配置引脚预留测试点。 
- 丝印标识： 建议对电源测试点、接口进行清晰标识。