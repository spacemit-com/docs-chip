---
title: V100 CRB用户指南
sidebar_position: 1
---

# V100 CRB用户指南

## 1. 安全须知
- 电气安全：在连接电源前，请确保电源电压和极性符合本指南中的规定。错误的连接可能导致板卡损坏、火灾或人身伤害。
- 静电防护：本板卡包含对静电敏感的元器件。操作时请佩戴防静电手环，手环夹在机箱上，机箱放置在防静电工作台上。
- 发热：某些组件（如处理器、电源芯片）在运行时可能会变得很烫。请勿在通电时触摸板卡，以免烫伤。
- 热插拔：仅前置背板的硬盘和PSU电源支持热插拔，其余组件或线缆需要在关机时才可进行更换。
- 使用环境：本 CRB 需装配在相应的机箱里使用。请在干燥、通风良好的环境中使用本CRB。避免在潮湿、多尘或有腐蚀性气体的环境中使用。

## 2. 产品概述
### 2.1. 产品简介
本 CRB 作为 V100 芯片评估板和参考设计板，支持 V100 芯片各模块的功能和性能测试。

本 CRB 还可作为一款适用于企业级应用、云计算、虚拟化、数据库、存储等场景的通用双路 2U 服务器的参考设计方案。该服务器具备高性能、高可靠性、易扩展等特点，满足多种业务需求。
### 2.2. 关键特性
#### 2.2.1. CPU 

- 型号：2颗SpacemiT V100 
- 核心数：46 核/路，共 92 核
- 主频：2.43 GHz
- 融合算力：25 TOPS @ INT8/路，共 50 TOPS
- PCIe：GEN5( 32 GT/s )，52 Lanes/路
#### 2.2.2. 内存
- 类型：DDR5 ECC Registered DIMM
- 最大速率：4800 MT/s
- 容量：每颗 CPU 支持 8 条 DDR5 RDIMM（1DPC），共 16 个插槽，最大容量 2 TB
#### 2.2.3. 存储
- 类型：支持 SATA/NVMe SSD
- 硬盘数量：最多 4 个 2.5 英寸 SATA，8 个 U.2 NVME，1 个 M.2 NVME SSD
- RAID 支持：SATA 3.0 RAID 0/1
#### 2.2.4. 网络
- 1 个由 BMC 提供的 1 GbE 管理网口
- 通过 Riser 支持扩展 2 张标准 PCIe 网卡
- 支持扩展 1 张 OCP 3.0 网卡
#### 2.2.5. 扩展 I/O
- 1 个 x16 Riser，支持双宽半长 PCIe GPU 卡
- 3 个 x8 Riser，支持 2 个 x8 标准 PCIe 网卡和 1 个 RAID 卡
- 1 个 OCP 接口，支持 OCP 网卡
#### 2.2.6. 电源
- 1+1 1600W 冗余热插拔电源
#### 2.2.7. 散热系统
- CPU TDP：120W
- 6 个 6056 风扇，最大转速 >20000 转/分钟
#### 2.2.8. 管理功能
- 远程管理：支持 SPS1202 BMC OCP 卡
- 监控：支持实时监控系统状态，包括温度、电压、功耗、风扇转速等
- 报警：支持硬件故障报警
#### 2.2.9. 机箱设计
- 尺寸：2U 机架式，标准 19 英寸机柜安装
- 材质：高强度钢材，确保结构稳固
- 前面板：提供电源按钮、复位按钮、健康状态指示灯、UID 按钮和指示灯、2×USB 接口、VGA 接口等
- 后面板：提供 UID 按钮和指示灯、电源接口、网络接口、VGA 接口、2×USB 接口等

## 3. 整机介绍
### 3.1. 机箱构造
![](./static/Chassis_Layout_Diagram.png)

1. 机箱底座
2. 前置硬盘模组
3. 风扇总成
4. 主板总成
5. PCIe 扩展模块
6. PCIe 扩展模块
7. 后置硬盘模组
8. 后置硬盘模组
9. 后窗总成
10. 理线架

**注：** 图片上5和8与文字描述不符，以文字描述为准。

### 3.2. 系统框图
![](./static/system_diagram.png)

### 3.3. 后面板介绍
![](./static/Rear_Panel_Layout_Diagram.png)

|序号|	名称|	序号|	名称|
|--|--|--|--|
|1	|Debug IO卡插槽|	2	|BMC TypeC 调试口（USB - BMC UART5）|
|3	|双路 USB3.0 TypeA 口（CPU0 PCIe A - USB）|	4|	BMC 1 GbE 管理网口|
|5	|VGA DB15 口|	6|	OCP 网卡插槽|
|7|	UID 按钮和 LED|	8	|PSU0 电源插槽|
|9	|PSU1 电源插槽	|10	|PCIe 网卡插槽|
|11	|PCIe 网卡插槽	|12	|RAID 卡插槽|
|13	|GPU 卡插槽|	14|	后置硬盘插槽2（备用）|
|15	|后置硬盘插槽|||

### 3.4. 前面板介绍
![](./static/Front_Panel_Layout_Diagram.png)

|序号	|名称	|序号	|名称|
|--|--|--|--|
|1	|开关机按钮和电源状态 LED|	2|	系统健康 LED|
|3	|未使用	|4	|未使用|
|5	|UID 按钮和 LED	|6|	CPU 复位按键|
|7	|未使用|	8	|未使用|
|9	|未使用|	10|	VGA DB15 接口|
|11	|双路 USB 3.0 接口（CPU0 PCIe A - USB）|||

## 4. CRB主板介绍
### 4.1. 主板逻辑框图
![](./static/CRB_motherboard_logic_diagram.png)

### 4.2. 主板丝印图
![](./static/CRB_Motherboard_Silkscreen_Diagram.png)

### 4.3. 主板接口介绍
#### 4.3.1. DDR
最大支持 16 条 DDR5 RDIMM 内存，2颗 CPU 对应的内存槽位配置应一致，内存的品牌和型号也应一致。

![](./static/DDR_interface.png)

#### 4.3.2. PCIe
- CPU0 的 PCIe A-Lane x2x1x1 分别连接到 M.2 M-key、BMC 和 PCIe-USB；

- CPU0 的 PCIe D-Lane 8~15 和CPU1 的 PCIe C-Lane 8~15 用于 C2C 通信；
- 其余 PCIe 均连接到 x8 MCIO 连接器，如下：

|CPU 编号|	PCIe 序号|	MCIO 编号|	连接器序号|	用途|
|--|--|--|--|--|
|CPU0|	PCIe B-Lane0~7|	MCIO7|	J43|	接 Riser cable ( X8 Lane )，转接 PCIe 网卡|
|CPU0|	PCIe B-Lane8~15|	MCIO8|	J44|	接 Riser cable ( X8 Lane )，转接 PCIe 网卡|
|CPU0|	PCIe C-Lane0~7|	MCIO1|	J45|	opt1：通过 MCIO cable接硬盘背板，控制 1 个 SSD 盘<br>opt2：接Riser cable ( X8 Lane )，转接 PCIe RAID 卡|
|CPU0|	PCIe C-Lane8~15|	MCIO2|	J46|	通过 MCIO cable接硬盘背板，控制 2 个 SSD 盘|
|CPU0|	PCIe D-Lane0~7|	MCIO3|	J47|	通过 MCIO cable接硬盘背板，控制 1 个 SSD 盘|
|CPU1|	PCIe A-Lane0~3|	MCIO11|	J53|	仅用于 PCIe A 一致性测试|
|CPU1|	PCIe B-Lane0~7|	MCIO9|	J48|	接 Riser cable ( X16 Lane )，转接 PCIe GPU卡|
|CPU1|	PCIe B-Lane8~15|	MCIO10|	J49|	接 Riser cable ( X16 Lane )，转接 PCIe GPU 卡|
|CPU1|	PCIe C-Lane0~7|	MCIO4|	J50|	通过 MCIO cable 接硬盘背板，控制 1 个 SSD 盘|
|CPU1|	PCIe D-Lane0~7|	MCIO6|	J51|	通过 MCIO cable 接硬盘背板，控制 1 个 SSD 盘|
|CPU1|	PCIe D-Lane8~15|	MCIO5|	J52|	通过 MCIO cable 接硬盘背板，控制 1 个 SSD 盘|

- 如果需要使用 OCP 网卡，使用 MCIO cable 连接 MCIO8 和 MCIO12( J141 )；


#### 4.3.3. 电源接口
|模块	|连接器序号	|说明|
|--|--|--|
|前置背板|	J127,J128|	冗余 1 个，可用于连接第二块背板用于测试|
|风扇板|	J74,J75|	V1、V2 版本支持 6 风扇，最大功率 500W|
|风扇板|	J168|	V3 版本增加 J168，最多支持 12 风扇，最大功率 1000W|
|后置背板|	J117,J118|	冗余 1 个，可用于连接第二块背板用于测试|
|后置背板|J117	|	V2 版本将 J117 改为 8PIN 背板电源|
|后置背板|	J170|	V3 版本增加 J170 8PIN 背板电源|
|Riser cable|	J150,J151,J152|	6P Riser cable 电源 ( 250mm )|
|Riser cable|	J139|	4P Riser cable电源 ( 600mm )，V3 版本将 J139 改为 6P Riser cable 电源|
|Riser cable|	J166, J167|	V2 版本增加 J166、J167 两个 6P Riser cable 电源|
|Riser cable|	J169|	V3 版本增加 J169 为 6P Riser cable 电源|
|GPU 卡|	J119|	V1 版本支持 1 个 600W GPU|
|GPU 卡|	J165|	V2、V3 版本增加 J165, 最多支持 2 个 600W GPU|


#### 4.3.4. 其他接口
其它排针接口详见原理图。

### 4.4. 模式配置
系统硬件提供的CRB已完成相关配置，一般情况下无需修改。

#### 4.4.1. 主从配置
CRB 默认配置为双路 CPU 模式（MULTI CHIP），且 CPU0 为 Master，CPU1 为 Slave。如要修改主从配置，请调整相应电阻。

|PIN|	高电平|	低电平|
|--|--|--|
|MODE|	MULTI|  SINGLE|
|ID|	SLAVE|	MASTER|

![](./static/multi_chip_set.png)

#### 4.4.2. Boot Mode
|功能|连接器序号|说明|
|--|--|--|
|CPU0 Boot mode|J60|![](./static/J60.png)|
|CPU1 Boot mode|J61|![](./static/J61.png)|

|Design note: BOOT mode truth table|||
|--|--|--|
|SEL0|SEL1|mode|
|L|L|RCPU, BROM/SPI NOR|
|L|H|RCPU, SPI XIP(need config efuse)|
|H|X|ACPU(need config efuse)| 




#### 4.4.3. BIOS Flash 选择
CPU0 有主、备两个 BIOS，且均可以通过 BMC 进行升级。

![](./static/bypass_switch.png)

可以通过 J58 手动快速设置 Flash 通路：
|连接器|option|
|--|--|
|J58	|opt1( default )：不做任何短接，CPU0 - PRI BIOS Flash|
|J58	|opt2：仅短接5和6，CPU0 - SEC BIOS Flash|
|J58	|opt3：仅短接3和4， BMC - PRI BIOS Flash|
|J58	|opt4：仅短接3和4、5和6，BMC - SEC BIOS Flash|
|J58	|opt5：仅短接1和2，Bypass MUX，配合电阻配置测试 QSPI 最大速率|

**注：** J58 手动设置仅用于调试；产品应用时，应不做任何短接，由 BMC 设置 Flash 通路。

![](./static/bios_flash.png)

#### 4.4.4. LPC/eSPI 选择
J129 为 CPU0 LPC 总线的连接器，J130 为 BMC LPC/eSPI 复用总线的连接器，J131 为 CPU0 eSPI 总线的连接器。
- 如果 CPU0 与 BMC 直接选择 LPC 通信，则使用跳帽线短接 J129 和 J130 的 PIN1~PIN9；
- 如果 CPU0 与 BMC 直接选择 eSPI 通信，则使用跳帽线短接 J131 和 J130 的 PIN1~PIN9；
- 如果做 DFX，则 J131 为 DFX JTAG的连接器；

**注：** SEL 信号可以控制 BMC 进行 LPC 或 eSPI 切换，必须在断电状态下切换。

![](./static/LPC_eSPI.png)

#### 4.4.5. JTAG 配置
##### 4.4.5.1. 连接方式
CRB 支持使用 J-Link 等调试器连接 J59（电平 1.8 V）进行 JTAG 连接；
##### 4.4.5.2. 菊花链配置
CRB JTAG 配置默认是接口与 CPU0 和 CPU1 形成菊花链连接，如果只连 CPU0 需要通过修改电阻配置。
|Design note:||
|--|--|
|daisy chain | NC：R1266|
|bypass CPU1 | NC：R1265，R1260，R1262，R1264，R1268，R1270|

#### 4.4.6. Test mode 配置
|功能|	连接器序号|说明|
|--|--|--|
|CPU0 Test mode|J62|![](./static/J62.png)|
|CPU1 Test mode|J63|![](./static/J63.png)|
|DFX JTAG|J131||
|B2-B27 测试点||![](./static/B2-B27.png)|
|PVT 测试点|J156<br>J157<br>J158<br>J159<br>J160<br>J161<br>J162<br>J163|![](./static/PVT.png)|

### 4.5. CRB电源状态介绍
||||
|--|--|--|
|G3	|断电（机械关机/深度睡眠）	|未接入220V AC电源，主板仅RTC工作。|
|S5	|待机	|系统关闭，CPU断电。但电源仍可由按钮或网络唤醒，<br>主板有部分待机电压（如CPLD，BMC等仍在工作）。|
|S4|	休眠|	内存内容保存到硬盘，系统深度休眠。|
|S3	|睡眠	|CPU 停止工作，但内存保持供电以维持内容。|
|S0	|开机	|系统完全运行。|
|S0ix	|空闲低功耗	|S0 状态下的低功耗模式。软件节电策略。|

给机箱接通 220V AC 电源后，CPLD 自动启动。完成后开启各路 STBY 电源，检查 BMC 状态，如果都正常，则点亮led_power_yellow 灯，指示服务器处于 S5（待机）状态。
	
CPLD 收到开机信号（开关机按键或BMC信号）后，按指定顺序开启 CPU 各路电源并检查 power good 信号，检测到 core 电 power good 为高电平后，依次释放 BIOS 和 CPU 的 reset 信号，然后点亮 led_power_green 灯，指示服务器处于 S0（开机）状态。

### 4.6. 按键和LED介绍
![](./static/LED_introduce.png)

## 5. BMC子卡介绍
BMC 子卡板框和主要器件如下图：

![](./static/BMC_overview.png)

## 6. 开始使用
常规使用时，应将 CRB 安装在机箱内。接入220V AC电源前，应根据需求完成配置，并安装好子卡和 CPU。单板使用时，务必注意散热，避免 CPU 过热损坏。
### 6.1. 上电（G3->S5）
给机箱接通 220V AC 电，查看左挂耳的开机按键或主板右侧的 POWER 灯（D164）。黄灯闪烁说明服务器正在进入S5状态；黄灯常亮说明服务器已处于 S5 状态，此时可以进行开关机，也可以与BMC通信。
### 6.2. 开机（S5->S0）
S5 状态下可通过以下 4 种方法开机：
1. 短按左挂耳的开机按键；
2. 短按 CRB 主板右侧的 POWER 按键（SW6）；
3. BMC 通过 I2C 给 CPLD 发送开机命令；
4. BMC 发送 bmc_onctrl 信号下降沿通知 CPLD 进行开机。

CPLD收到开机命令后，会根据CPU上电顺序要求进行上电开机。查看左挂耳的开机按键或主板右侧的 POWER 灯（D163），绿灯闪烁说明服务器正在进入 S0 状态；绿灯常亮说明服务器已处于 S0 状态，此时已完成上电，CPU开始启动。
### 6.3. 关机（S0->S5）
S0 状态下可以通过以下 5 种方法关机：
1. 在操作系统里向 CPU 发起关机命令；
2. 长按左挂耳的开机按键 6 秒以上；
3. 长按 CRB 主板右侧的 POWER 按键（SW6） 6 秒以上；
4. BMC 通过 I2C 给 CPLD 发送关机命令；
5. BMC 发送 bmc_onctrl 信号下降沿通知 CPLD 进行关机。CPLD 收到关机命令后，开始按顺序给 CPU 掉电，掉电完成后，POWER 黄灯常亮，说明服务器进入 S5 状态。

**注：** 正常关机时应采用方法1；方法2、3、4、5为强制关机，仅当 CPU 无响应时进行强制关机。
### 6.4. 下电（S5->G3）
在 S5 状态下，断开 220V AC 电即可。
