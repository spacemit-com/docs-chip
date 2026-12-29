---
title: SpacemiT BIOS 用户指南
sidebar_position: 6
---

# SpacemiT BIOS 用户指南

## 1. 概述

SpacemiT BIOS Setup Utility是一个基于 UEFI 的系统配置工具，允许用户查看系统信息并配置硬件参数。本指南详细介绍了BIOS设置界面中的所有菜单项和配置选项。

### 1.1. 主要功能

- 查看系统硬件信息（CPU、内存、磁盘等）
- 配置启动选项和启动顺序
- 设置网络栈参数
- 调整CPU频率和电压
- 配置PCIe通道
- 管理BMC设置

---

## 2. 进入BIOS设置

### 2.1. 进入方法

1. 开机或重启系统
2. 在开机自检（POST）期间按下 `F2` 或 `ESC` 键
3. 系统将进入 BIOS Setup Utility 主界面

> **提示：** 开机时屏幕会显示 "Press `F2` or `Esc` to Setup"

---

## 3. 主菜单

### 3.1. 界面显示

```
/------------------------------------------------------------------------------\
|                             BIOS Setup Utility                               |
\------------------------------------------------------------------------------/
                                                                                
                                                         Display system         
 > System Information                                    informations.          
 > Boot Manager Configuration                                                   
 > BMC Configuration                                                            
 > Network Stack Configuration                                                  
 > Chipset Configuration                                                        
 > ACPI Configuration                                                           
 > Device Manager                                                               
 > Boot Manager                                                                 
 > Boot Maintenance Manager                                                     
                                                                                
   Select Language            <English>                                         
                                                                                
   System Date                [01/01/2025]                                      
   System Time                [05:54:39]                                        
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 3.2. 主菜单项说明

#### 3.2.1. 配置菜单（按显示顺序）

1. **System Information** - 查看系统硬件和固件详细信息
2. **Boot Manager Configuration** - 配置启动选项和启动顺序
3. **BMC Configuration** - 配置BMC（基板管理控制器）设置
4. **Network Stack Configuration** - 配置UEFI网络栈设置
5. **Chipset Configuration** - 配置芯片组相关设置
6. **ACPI Configuration** - 配置ACPI相关设置
7. **Device Manager** - 管理系统设备
8. **Boot Manager** - 选择启动设备
9. **Boot Maintenance Manager** - 启动维护管理

#### 3.2.2. 系统设置项

- **Select Language** - 选择BIOS界面语言（默认：English）
- **System Date** - 显示和修改系统日期（格式：MM/DD/YYYY）
- **System Time** - 显示和修改系统时间（24小时制，格式：HH:MM:SS）

#### 3.2.3. 右侧帮助区域

当光标停留在某个菜单项上时，右侧会显示该项的简要说明。例如：
- System Information: "Display system informations."

#### 3.2.4. 底部快捷键说明

- **^v (↑↓)** - 在菜单项之间上下移动光标
- **Enter** - 进入选中的菜单项
- **Esc** - 退出当前菜单或返回上级
- **F9** - 恢复默认设置（Reset to Defaults）
- **F10** - 保存设置并退出（Save）

---

## 4. 系统信息

**菜单路径：** 主菜单 → System Information

### 4.1. 主界面显示

```
/------------------------------------------------------------------------------\
|                            System Information                                |
\------------------------------------------------------------------------------/
                                                                                
 BIOS Information                                                               
 ────────────────────────────────────────────────────────────────────────      
 BIOS Vendor              SpacemiT                                              
 BIOS Version             1.0.0                                                 
 BIOS Release Date        05/15/2026                                            
                                                                                
 Product Information                                                            
 ────────────────────────────────────────────────────────────────────────      
 Manufacturer             SpacemiT Co., Ltd.                                    
 Product Name             K1 Matrix Server                                      
 Serial Number            SN123456789                                           
 UUID                     12345678-1234-1234-1234-123456789ABC                  
                                                                                
 Board Information                                                              
 ────────────────────────────────────────────────────────────────────────      
 Board Name               K1 Matrix Mainboard                                   
 Board Version            Rev 1.0                                               
                                                                                
 > CPU Information                                                              
 > Memory Information                                                           
 > Disk Information                                                             
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 4.2. 信息说明

#### 4.2.1. BIOS Information（BIOS信息）

所有项目均为只读，显示当前BIOS固件信息：

- **BIOS Vendor** - BIOS供应商名称
- **BIOS Version** - 当前BIOS版本号
- **BIOS Release Date** - BIOS发布日期

#### 4.2.2. Product Information（产品信息）

所有项目均为只读，显示产品硬件信息：

- **Manufacturer** - 产品制造商
- **Product Name** - 产品型号名称
- **Serial Number** - 产品序列号
- **UUID** - 系统唯一标识符（Universally Unique Identifier）

#### 4.2.3. Board Information（主板信息）

所有项目均为只读，显示主板信息：

- **Board Name** - 主板名称
- **Board Version** - 主板版本

### 4.3. 子菜单

#### 4.3.1. CPU Information（处理器信息）

**菜单路径：** 主菜单 → System Information → CPU Information

显示处理器的详细信息（动态生成，按每颗 CPU Socket 分别列出）：
- Manufacturer（制造商）
- Version（型号）
- Family（系列）
- CPU Type（CPU 类型，如 X100 / KHM-V2）
- Current Speed（当前频率）
- Max Speed（最大频率）
- Core Count（核心数量）
- Active / Total Cores（激活核心数 / 总核心数）
- L1 Instruction Cache / L1 Data Cache（L1 指令缓存 / L1 数据缓存）
- L2 Cache（L2 缓存）
- L3 Cache（L3 缓存）
- MMU（MMU 信息）

> **说明：** CPU 信息页面项目为动态生成，部分项目在硬件未提供对应 SMBIOS 数据时可能显示为 "To Be Filled By O.E.M." 或者 "Unknown"。

#### 4.3.2. Memory Information（内存信息）

**菜单路径：** 主菜单 → System Information → Memory Information

显示内存的详细信息：

**总体信息：**
- Total Size（总容量）
- Current Speed（当前频率）

**各内存条详细信息（动态生成）：**
- Manufacturer（制造商）
- Serial Number（序列号）
- Part Number（型号）
- Type（类型，如 DDR4/DDR5）
- Size（容量）
- Max Speed（最大频率）
- Rank（Rank 数量）

#### 4.3.3. Disk Information（磁盘信息）

**菜单路径：** 主菜单 → System Information → Disk Information

显示所有存储设备的详细信息（动态生成）：
- 磁盘型号
- 容量
- 接口类型（SATA/NVMe/SAS）
- 序列号

若系统未识别到任何存储设备，该页面会显示 "No disks on the system" 提示。

> **注意：** 系统信息页面的所有内容均为只读，不可修改。

---

## 5. 启动管理器配置

**菜单路径：** 主菜单 → Boot Manager Configuration

### 5.1. 界面显示

```
/------------------------------------------------------------------------------\
|                       Boot Manager Configuration                             |
\------------------------------------------------------------------------------/
                                                                                
 Setup Prompt Timeout     [10]                                                  
 Quiet Boot               [Enabled]                                             
                                                                                
 Set Boot Options                                                               
 ────────────────────────────────────────────────────────────────────────      
                                                                                
 > Change Boot Category                                                         
 > Change HDD Boot Priority                                                     
 > Change CDROM Boot Priority                                                   
 > Change PXE Boot Priority                                                     
 > Change USB Boot Priority                                                     
 > Change Other Boot Priority                                                   
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 5.2. 配置项说明

#### 5.2.1. Setup Prompt Timeout
- **范围：** 0 - 65535 秒
- **默认值：** 10
- **说明：** 等待按键进入BIOS设置的时间。0表示不等待直接启动，65535(0xFFFF)表示无限等待。

#### 5.2.2. Quiet Boot
- **选项：** Disabled / Enabled
- **默认值：** Enabled
- **说明：** 启用或禁用静默启动
  - **Disabled**：显示详细启动信息
  - **Enabled**：显示简洁启动画面（Quiet Boot 屏幕）

### 5.3. 启动类别说明

| 启动类别 | 说明 | 应用场景 |
|----------|------|----------|
| **HDD** | 硬盘启动，包含所有SATA/SAS/NVMe硬盘和SSD | 通常用于安装操作系统 |
| **CDROM/DVDROM** | 光驱启动，包含所有光驱设备 | 通常用于安装介质 |
| **PXE** | 网络启动，通过网络从PXE服务器启动 | 需要启用Network Stack，用于批量部署 |
| **USB** | USB设备启动，包含USB存储设备 | 常用于系统安装或恢复 |
| **Other** | 其他类型的启动设备，如UEFI Shell等 | 特殊用途 |

> **说明：**
> - **Change Boot Category** 用于调整 5 个启动类别（HDD / CDROM / PXE / USB / Other）之间的相对优先级。
> - **Change xxx Boot Priority** 子菜单用于在某个类别内部调整具体启动项的顺序。
> - 启动管理器会在每次启动时刷新启动项列表：自动验证 OS 加载器是否存在，移除指向已不存在文件的过期启动项，并在 UEFI short-form 设备路径下做兼容处理。

### 5.4. 配置建议

- **生产服务器**：设置较长超时（10-30秒）便于故障排查
- **桌面系统**：设置较短超时（3-5秒）加快启动
- **调试环境**：禁用Quiet Boot以查看详细信息
- **正式环境**：启用Quiet Boot提供更好的用户体验

---

## 6. BMC配置

**菜单路径：** 主菜单 → BMC Configuration

### 6.1. 主界面显示

```
/------------------------------------------------------------------------------\
|                            BMC Configuration                                 |
\------------------------------------------------------------------------------/
                                                                                
 Firmware Revision        1.23                                                  
 IPMI Version             2.0                                                   
 IPMI Interface Type      KCS                                                   
 Self Test Result         Passed                                                
 BMC Dedicated LAN MAC Address  00:11:22:33:44:55                               
                                                                                
 Serial Over Lan          [Disabled]                                            
 Restore AC power loss    [Power Off]                                           
                                                                                
 > BMC Network Configuration                                                    
 > BMC Watchdog Timer Configuration                                             
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

> **显示条件：** `BMC Dedicated LAN MAC Address` 仅在 BMC 专用网口存在时显示。若仅检测到共享网口（NCSI），该项将被自动隐藏。

### 6.2. 配置项说明

#### 6.2.1. Firmware Revision（只读）
- **说明：** 显示BMC固件版本

#### 6.2.2. IPMI Version（只读）
- **说明：** 显示IPMI协议版本

#### 6.2.3. IPMI Interface Type（只读）
- **说明：** 显示IPMI接口类型
- **可能值：** KCS / SMIC / BT / SSIF

#### 6.2.4. Self Test Result（只读）
- **说明：** 显示BMC自检结果
- **可能值：** Passed / Error / Not implemented / Fatal hardware error

#### 6.2.5. BMC Dedicated LAN MAC Address（只读）
- **说明：** 显示BMC专用网口的MAC地址
- **显示条件：** 仅在存在 BMC 专用网口时显示

#### 6.2.6. Serial Over Lan
- **选项：** Disabled / Enabled
- **默认值：** Enabled
- **说明：** 启用或禁用串口重定向到网络功能（SOL）

#### 6.2.7. Restore AC power loss
- **选项：** Power Off / Power On / Last State
- **默认值：** Power On
- **说明：** 设置断电后恢复供电时的系统状态
  - **Power Off**：保持关机状态
  - **Power On**：自动开机
  - **Last State**：恢复到断电前的状态

### 6.3. BMC Watchdog Timer Configuration（BMC看门狗定时器配置）

**菜单路径：** 主菜单 → BMC Configuration → BMC Watchdog Timer Configuration

#### 6.3.1. 界面显示

```
/------------------------------------------------------------------------------\
|                   BMC Watchdog Timer Configuration                           |
\------------------------------------------------------------------------------/
                                                                                
 BIOS FRB2 Watchdog Timer         [Disabled]                                    
                                                                                
 OS Load Watchdog Timer           [Disabled]                                    
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

> **说明：** Timeout / Action 两行仅在对应的 Watchdog Timer 设为 Enabled 时才会显示。启用后界面将展开为：

```
 BIOS FRB2 Watchdog Timer         [Enabled]                                     
   BIOS FRB2 Watchdog Timer Timeout  [20]                                       
   BIOS FRB2 Watchdog Timer Action   [No Action]                                
                                                                                
 OS Load Watchdog Timer           [Enabled]                                     
   OS Load Watchdog Timer Timeout    [10]                                       
   OS Load Watchdog Timer Action     [No Action]                                
```

#### 6.3.2. 配置项说明

##### 6.3.2.1. BIOS FRB2 Watchdog Timer
- **选项：** Disabled / Enabled
- **默认值：** Disabled
- **说明：** 启用或禁用BIOS FRB2（Fault Resilient Boot）看门狗定时器

##### 6.3.2.2. BIOS FRB2 Watchdog Timer Timeout
- **范围：** 1 - 100 分钟
- **默认值：** 20
- **说明：** 设置BIOS FRB2看门狗超时时间
- **显示条件：** 仅在 BIOS FRB2 Watchdog Timer 启用时显示

##### 6.3.2.3. BIOS FRB2 Watchdog Timer Action
- **选项：** No Action / Hard Reset / Power Down / Power Cycle
- **默认值：** No Action
- **说明：** 选择看门狗超时后的动作
- **显示条件：** 仅在 BIOS FRB2 Watchdog Timer 启用时显示

##### 6.3.2.4. OS Load Watchdog Timer
- **选项：** Disabled / Enabled
- **默认值：** Disabled（由 `PcdBmcConfigOsLoadWdtEnableDefault` 决定）
- **说明：** 启用或禁用OS加载看门狗定时器

##### 6.3.2.5. OS Load Watchdog Timer Timeout
- **范围：** 1 - 100 分钟
- **默认值：** 10
- **说明：** 设置OS加载看门狗超时时间
- **显示条件：** 仅在 OS Load Watchdog Timer 启用时显示

##### 6.3.2.6. OS Load Watchdog Timer Action
- **选项：** No Action / Hard Reset / Power Down / Power Cycle
- **默认值：** No Action
- **说明：** 选择看门狗超时后的动作
- **显示条件：** 仅在 OS Load Watchdog Timer 启用时显示

> **说明：** 看门狗定时器用于监控系统启动过程。如果在设定时间内系统未能正常启动，将执行指定的恢复动作。

### 6.4. BMC Network Configuration（BMC网络配置）

**菜单路径：** 主菜单 → BMC Configuration → BMC Network Configuration

#### 6.4.1. 界面显示

```
/------------------------------------------------------------------------------\
|                        BMC Network Configuration                             |
\------------------------------------------------------------------------------/
                                                                                
 Dedicated Network Configuration                                                
 ────────────────────────────────────────────────────────────────────────      
 IP Mode                  [IPv4 & IPv6]                                         
 IPv4 Source              [DHCP]                                                
   IPv4 Address           [192.168.1.100]                                       
   IPv4 Subnet Mask Address [255.255.255.0]                                     
   IPv4 Gateway Address   [192.168.1.1]                                         
 IPv6 Source              [DHCP]                                                
   IPv6 Address           [fe80::1]                                             
   IPv6 Gateway Address   [::]                                                  
   IPv6 Prefix Length     [64]                                                  
                                                                                
 NCSI Network Configuration                                                     
 ────────────────────────────────────────────────────────────────────────      
 IP Mode                  [IPv4 & IPv6]                                         
 IPv4 Source              [DHCP]                                                
   IPv4 Address           [192.168.1.101]                                       
   IPv4 Subnet Mask Address [255.255.255.0]                                     
   IPv4 Gateway Address   [192.168.1.1]                                         
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

> **显示条件：**
> - `Dedicated Network Configuration` 整块仅在检测到 BMC 专用网口时显示。
> - `NCSI Network Configuration` 整块仅在检测到共享（NCSI）网口时显示。
> - IPv4 相关项在 IP Mode 为 `IPv6` 时被隐藏；IPv6 相关项在 IP Mode 为 `IPv4` 时被隐藏。
> - Static 模式下三项 IP 参数为可编辑字符串；DHCP 模式下被置灰，仅作为查看用途。

#### 6.4.2. 配置项说明
Dedicated Network Configuration（专用网口配置）

##### 6.4.2.1. IP Mode
- **选项：** IPv4 / IPv6 / IPv4 & IPv6
- **默认值：** IPv4 & IPv6
- **说明：** 选择IP协议模式

##### 6.4.2.2.  IPv4 Source
- **选项：** Static / DHCP
- **默认值：** DHCP
- **说明：** 选择IPv4地址获取方式
  - **Static**：手动配置IP参数
  - **DHCP**：自动获取IP参数
- **显示条件：** 仅在 IP Mode 为 `IPv4` 或 `IPv4 & IPv6` 时显示

##### 6.4.2.3. IPv4 Address
- **格式：** xxx.xxx.xxx.xxx（长度 7~15 字符）
- **说明：** 查看和配置IPv4地址（仅在Static模式下可编辑）

##### 6.4.2.4. IPv4 Subnet Mask Address
- **格式：** xxx.xxx.xxx.xxx（长度 7~15 字符）
- **说明：** 查看和配置IPv4子网掩码（仅在Static模式下可编辑）

##### 6.4.2.5. IPv4 Gateway Address
- **格式：** xxx.xxx.xxx.xxx（长度 7~15 字符）
- **说明：** 查看和配置IPv4网关地址（仅在Static模式下可编辑）

##### 6.4.2.6. IPv6 Source
- **选项：** Static / DHCP
- **默认值：** DHCP
- **说明：** 选择IPv6地址获取方式
- **显示条件：** 仅在 IP Mode 为 `IPv6` 或 `IPv4 & IPv6` 时显示

##### 6.4.2.7. IPv6 Address
- **格式：** IPv6 字符串（长度 2~40 字符）
- **说明：** 查看和配置IPv6地址（仅在Static模式下可编辑）

##### 6.4.2.8.  IPv6 Gateway Address
- **格式：** IPv6 字符串（长度 2~40 字符）
- **说明：** 查看和配置IPv6网关地址（仅在 IPv6 Source 为 Static 时显示并可编辑；DHCP 模式下隐藏）

##### 6.4.2.9. IPv6 Prefix Length
- **范围：** 0 - 128
- **默认值：** 0
- **说明：** 查看和配置IPv6前缀长度（仅在Static模式下可编辑）

##### 6.4.2.10. NCSI Network Configuration（共享网口配置）

配置项与 Dedicated Network Configuration 完全相同（包括 IPv4 / IPv6 全部字段及显示条件），但作用于通过 NCSI（Network Controller Sideband Interface）协议与主机共享的物理网口。

> **注意：**
> - **Dedicated Network**：BMC专用网口配置，使用独立的物理网口
> - **NCSI Network**：共享网口配置，与主机共享物理网口
> - 两个网口段是否出现完全由硬件实际可见的网口决定，BIOS 会自动隐藏不存在的网口段。

---

## 7. 网络栈配置

**菜单路径：** 主菜单 → Network Stack Configuration

### 7.1. 界面显示

```
/------------------------------------------------------------------------------\
|                      Network Stack Configuration                             |
\------------------------------------------------------------------------------/
                                                                                
 Network Stack            [Enabled]                                             
  IPv4 PXE Support        [Disabled]                                            
  IPv6 PXE Support        [Disabled]                                            
  IPv4 HTTP Support       [Disabled]                                            
  IPv6 HTTP Support       [Disabled]                                            
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 7.2. 配置项说明

#### 7.2.1. Network Stack
- **选项：** Disabled / Enabled
- **默认值：** Enabled（K1matrix EVB/FPGA 平台通过 `PcdNetworkStackConfigEnabledDefault` 覆盖为 TRUE；通用默认为 Disabled）
- **说明：** 启用或禁用UEFI网络栈支持。禁用后所有网络启动功能将不可用。
- **注意：** 修改需要重启生效

#### 7.2.2. IPv4 PXE Support
- **选项：** Disabled / Enabled
- **默认值：** Disabled（由 `PcdNetworkStackConfigIpv4PxeSupportDefault` 决定，当前为 FALSE）
- **说明：** 启用或禁用UEFI IPv4 PXE支持。用于通过IPv4网络进行PXE启动。
- **显示条件：** 仅在Network Stack启用时显示

#### 7.2.3. IPv6 PXE Support
- **选项：** Disabled / Enabled
- **默认值：** Disabled（由 `PcdNetworkStackConfigIpv6PxeSupportDefault` 决定，当前为 FALSE）
- **说明：** 启用或禁用UEFI IPv6 PXE支持。用于在IPv6网络环境中进行PXE启动。
- **显示条件：** 仅在Network Stack启用时显示

#### 7.2.4. IPv4 HTTP Support
- **选项：** Disabled / Enabled
- **默认值：** Disabled（由 `PcdNetworkStackConfigIpv4HttpSupportDefault` 决定，当前为 FALSE）
- **说明：** 启用或禁用UEFI IPv4 HTTP支持。用于通过HTTP协议下载启动镜像。
- **显示条件：** 仅在Network Stack启用时显示

#### 7.2.5. IPv6 HTTP Support
- **选项：** Disabled / Enabled
- **默认值：** Disabled（由 `PcdNetworkStackConfigIpv6HttpSupportDefault` 决定，当前为 FALSE）
- **说明：** 启用或禁用UEFI IPv6 HTTP支持。用于在IPv6网络中使用HTTP启动。
- **显示条件：** 仅在Network Stack启用时显示

### 7.3. 配置建议

- **桌面环境**：如不需要网络启动，可禁用Network Stack以加快启动速度
- **服务器环境**：建议启用IPv4 PXE用于系统批量部署
- **数据中心**：根据网络架构选择IPv4或IPv6支持
- **云环境**：建议启用HTTP支持

---

## 8. 芯片组配置

**菜单路径：** 主菜单 → Chipset Configuration

### 8.1. 主界面显示

```
/------------------------------------------------------------------------------\
|                         Chipset Configuration                                |
\------------------------------------------------------------------------------/
                                                                                
 > CPU Configuration                                                            
 > Memory Configuration                                                         
 > PCIe Configuration                                                           
 > MISC Configuration                                                           
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 8.2. CPU Configuration（CPU配置）

**菜单路径：** 主菜单 → Chipset Configuration → CPU Configuration

#### 8.2.1. 界面显示

CPPC 启用（默认）时：

```
/------------------------------------------------------------------------------\
|                           CPU Configuration                                  |
\------------------------------------------------------------------------------/
                                                                                
 Active Cores             [All Cores]                                           
 CPPC                     [Enabled]                                             
 NOC Frequency            [Auto]                                                
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

CPPC 禁用时，会额外展开 CPU Frequency / CPU Voltage 两项：

```
 Active Cores             [All Cores]                                           
 CPPC                     [Disabled]                                            
 CPU Frequency            [Auto]                                                
 CPU Voltage              [Auto]                                                
 NOC Frequency            [Auto]                                                
```

#### 8.2.2. 配置项说明

##### 8.2.2.1. Active Cores
- **选项：** All Cores / X100 Cores / KHM-V2 Cores
- **默认值：** All Cores
- **说明：** 选择激活的CPU核心组合
  - **All Cores**：同时激活 X100 与 KHM-V2 核
  - **X100 Cores**：仅激活 X100 核（高频核），并解锁更高频率档位 2130MHz / 2420MHz
  - **KHM-V2 Cores**：仅激活 KHM-V2 核

##### 8.2.2.2. CPPC
- **选项：** Disabled / Enabled
- **默认值：** Disabled
- **说明：** 启用或禁用 CPPC（Collaborative Processor Performance Control）功能。
- **影响：** 启用 CPPC 时，CPU 频率与电压由 CPPC 自动调度，BIOS 不再显示 `CPU Frequency` 与 `CPU Voltage` 两项。要手动指定频率/电压，必须先将 CPPC 设为 Disabled。

##### 8.2.2.3. CPU Frequency
- **选项：** Auto / 1400MHz / 1650MHz / 1800MHz / 2100MHz / 2130MHz / 2420MHz
- **默认值：** Auto
- **说明：** 选择CPU运行频率
- **显示条件：**
  - 仅在 CPPC = Disabled 时显示
  - 2130MHz 与 2420MHz 仅在 Active Cores = X100 Cores 时可见

##### 8.2.2.4. CPU Voltage
- **选项：** Auto / 800mV / 900mV / 1000mV / 1020mV
- **默认值：** Auto
- **说明：** 选择CPU工作电压
- **显示条件：** 仅在 CPPC = Disabled 时显示

##### 8.2.2.5. NOC Frequency
- **选项：** Auto / 900MHz / 1100MHz / 1200MHz
- **默认值：** Auto
- **说明：** 选择NOC（Network on Chip）频率

> **警告：** 修改CPU频率和电压可能影响系统稳定性和功耗。`Auto` 由固件根据负载与核心配置自动选择最优值，建议优先使用。仅在调试或定制功耗/性能目标时再切换到固定档位。

### 8.3. Memory Configuration（内存配置）

**菜单路径：** 主菜单 → Chipset Configuration → Memory Configuration

#### 8.3.1. 界面显示

```
/------------------------------------------------------------------------------\
|                         Memory Configuration                                 |
\------------------------------------------------------------------------------/
                                                                                
 Memory Frequency         [Auto]                                                
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

#### 8.3.2. 配置项说明

##### 8.3.2.1.  Memory Frequency
- **选项：** Auto / 3200MHz / 4000MHz / 4400MHz / 4800MHz
- **默认值：** Auto
- **说明：** 选择内存运行频率。`Auto` 由 BIOS 根据 SPD 自动协商内存频率；选择固定档位前请确认所有内存条均支持目标频率，否则可能导致系统无法启动。

### 8.4. PCIe Configuration（PCIe配置）

**菜单路径：** 主菜单 → Chipset Configuration → PCIe Configuration

#### 8.4.1. 主界面显示

```
/------------------------------------------------------------------------------\
|                          PCIe Configuration                                  |
\------------------------------------------------------------------------------/
                                                                                
 > CPU0 PCIe Configuration                                                      
 > CPU1 PCIe Configuration                                                      
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

> **显示条件：** `CPU1 PCIe Configuration` 仅在第二颗 CPU Socket 存在时显示。仅单路平台时该项被隐藏。

#### 8.4.2. CPU0 / CPU1 PCIe Configuration（每颗 CPU 的 PCIe 配置）

**菜单路径：** 主菜单 → Chipset Configuration → PCIe Configuration → CPU0 / CPU1 PCIe Configuration

每颗 CPU 提供 12 个 PCIe Port（Port 0 ~ Port 11），按 3 个 Port 一组划分为 4 个 PCIe Sub：

| Sub | 包含 Port | CPU0（Socket0） | CPU1（Socket1） |
|-----|-----------|-----------------|-----------------|
| Sub0 | Port 0 ~ 2 | 固定 `x2x1x1`（灰显，不可改） | 固定 `x2x1x1`（灰显，不可改） |
| Sub1 | Port 3 ~ 5 | 可选 Auto / x16 / x8x8 / x8x4x4，默认 Auto | 可选 Auto / x16 / x8x8 / x8x4x4，默认 Auto |
| Sub2 | Port 6 ~ 8 | 可选 Auto / x16 / x8x8 / x8x4x4，默认 Auto | 固定 `x8x8`（灰显，不可改） |
| Sub3 | Port 9 ~ 11 | 固定 `x8x8`（灰显，不可改） | 可选 Auto / x16 / x8x8 / x8x4x4，默认 Auto |

> **说明：** CPU0 Sub3 与 CPU1 Sub2 因芯片C2C互联设计的原因，宽度被锁定为 `x8x8`。

##### 8.4.2.1. 界面显示（以 CPU0 为例）

```
/------------------------------------------------------------------------------\
|                       CPU0 PCIe Configuration                                |
\------------------------------------------------------------------------------/
                                                                                
 PCIe Sub0 Width          [x2x1x1]            (灰显)                            
 PCIe Sub1 Width          [Auto]                                                
 PCIe Sub2 Width          [Auto]                                                
 PCIe Sub3 Width          [x8x8]              (灰显)                            
                                                                                
   PCIe Sub0                                                                    
 > CPU0 PCIe Port 0                                                             
 > CPU0 PCIe Port 1                                                             
 > CPU0 PCIe Port 2                                                             
                                                                                
   PCIe Sub1                                                                    
 > CPU0 PCIe Port 3                                                             
 > CPU0 PCIe Port 4                                                             
 > CPU0 PCIe Port 5                                                             
                                                                                
   PCIe Sub2                                                                    
 > CPU0 PCIe Port 6                                                             
 > CPU0 PCIe Port 7                                                             
 > CPU0 PCIe Port 8                                                             
                                                                                
   PCIe Sub3                                                                    
 > CPU0 PCIe Port 9                                                             
   CPU0 PCIe Port 10 eFuse disabled                                             
 > CPU0 PCIe Port 11                                                            
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

##### 8.4.2.2. Sub Width 配置项说明

######  PCIe Sub0 Width
- **可选项：** `x2x1x1`（灰显，固定）
- **说明：** 配置 PCIe Sub0（Port 0 ~ 2）的通道宽度分配。当前硬件固定为 `x2x1x1`。

###### PCIe Sub1 Width
- **选项：** Auto / x16 / x8x8 / x8x4x4
- **默认值：** Auto
- **说明：** 配置 PCIe Sub1（Port 3 ~ 5）的通道宽度分配。

###### PCIe Sub2 Width
- **CPU0：** Auto / x16 / x8x8 / x8x4x4，默认 Auto
- **CPU1：** 固定 `x8x8`（灰显，不可改）
- **说明：** 配置 PCIe Sub2（Port 6 ~ 8）的通道宽度分配。

###### PCIe Sub3 Width
- **CPU0：** 固定 `x8x8`（灰显，不可改）
- **CPU1：** Auto / x16 / x8x8 / x8x4x4，默认 Auto
- **说明：** 配置 PCIe Sub3（Port 9 ~ 11）的通道宽度分配。

> **隐藏行为：**
> - 当某个 Sub 下所有 3 个 Port 均未实际存在时，对应的 `PCIe SubX Width` 行会被自动隐藏。
> - 当某个 Port 因 eFuse 烧录被永久关闭时，该端口的子菜单入口会被隐藏，取而代之的是一行只读提示：`CPU<n> PCIe Port <m> eFuse disabled`。
> - 因 C2C 互联专用，**CPU0 PCIe Port 10** 与 **CPU1 PCIe Port 7** 始终被强制隐藏（即使物理上存在）。

#### 8.4.3. CPU0 / CPU1 PCIe Port X（每个 PCIe 端口的配置）

**菜单路径：** 主菜单 → Chipset Configuration → PCIe Configuration → CPU0/CPU1 PCIe Configuration → CPU0/CPU1 PCIe Port X

每个 PCIe Port 都有独立的子菜单，用于查看链路状态和配置端口启用/速率。

##### 8.4.3.1. 界面显示

```
/------------------------------------------------------------------------------\
|                         CPU0 PCIe Port 0                                     |
\------------------------------------------------------------------------------/
                                                                                
 PCIe Link Width          x4                                                    
 PCIe Link Speed          Gen5                                                  
                                                                                
 PCIe Port                [Enabled]                                             
 PCIe Speed               [Auto]                                                
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

##### 8.4.3.2. 配置项说明

###### PCIe Link Width（只读）
- **说明：** 显示当前端口的实际链路宽度（动态读取自寄存器）。当端口未 Link 时显示 `N/A`。

###### PCIe Link Speed（只读）
- **说明：** 显示当前端口的实际链路速率（如 `Gen1` ~ `Gen5`，动态读取）。当端口未 Link 时显示 `N/A`。

###### PCIe Port
- **选项：** Disabled / Enabled
- **说明：** 启用或禁用该 PCIe 端口。禁用后端口在下次重启时不会被初始化。
- **注意：** 禁用后通过本菜单重新设为 Enabled 可恢复使用。

###### PCIe Speed
- **选项：** Auto / Gen1 / Gen2 / Gen3 / Gen4 / Gen5
- **默认值：** Auto
- **说明：** 限制该 PCIe 端口的最大协商速率
  - **Auto**：按设备能力自动协商
  - **Gen1 ~ Gen5**：将上限锁定为对应代际，用于兼容性调试

> **说明：** PCIe 通道宽度（Sub Width）决定每个插槽可用的最大通道数；PCIe Speed 决定每个端口的最大代际。请根据实际插卡需求进行配置。

### 8.5. MISC Configuration（其他配置）

**菜单路径：** 主菜单 → Chipset Configuration → MISC Configuration

#### 8.5.1. 界面显示

```
/------------------------------------------------------------------------------\
|                          MISC Configuration                                  |
\------------------------------------------------------------------------------/
                                                                                
 IOMMU                    [Disabled]                                            
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

#### 8.5.2. 配置项说明

##### 8.5.2.1. IOMMU
- **选项：** Disabled / Enabled
- **默认值：**  Disabled
- **说明：** 启用或禁用IOMMU（Input-Output Memory Management Unit）功能。IOMMU用于虚拟化环境中的设备直通和DMA保护。
- **平台状态：** 当前 V100 EVB 平台暂时关闭 IOMMU（原因是当前操作系统的IOMMU驱动尚未正式发布），后续硬件/软件验证完成后会重新默认开启。

---

## 9. ACPI配置

**菜单路径：** 主菜单 → ACPI Configuration

### 9.1. 界面显示

```
/------------------------------------------------------------------------------\
|                           ACPI Configuration                                 |
\------------------------------------------------------------------------------/
                                                                                
 O/S Hardware Description [ACPI]                                                
                                                       v                        
/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 9.2. 配置项说明

#### 9.2.1. O/S Hardware Description
- **选项：** Device Tree / ACPI
- **默认值：** ACPI
- **说明：** 选择向操作系统提供的硬件描述方式
  - **Device Tree**：使用设备树描述硬件，常用于嵌入式Linux系统
  - **ACPI**：使用ACPI表描述硬件，常用于标准服务器操作系统

> **注意：** 不同的操作系统可能需要不同的硬件描述方式。请根据您使用的操作系统选择合适的选项。修改后需要重启生效。

---

## 10. 设备管理器

**菜单路径：** 主菜单 → Device Manager

### 10.1. 说明

设备管理器用于查看和管理系统中的各种设备。具体内容根据系统硬件配置动态生成，可能包括：

- 网络设备配置
- 存储控制器设置
- USB控制器设置
- 其他PCI/PCIe设备

---

## 11. 启动管理器

**菜单路径：** 主菜单 → Boot Manager

### 11.1. 说明

启动管理器用于选择本次启动使用的设备。界面会列出所有可用的启动设备，包括：

- 硬盘（SATA/SAS/NVMe）
- USB存储设备
- 光驱
- 网络启动（PXE）
- UEFI Shell

选择某个设备后，系统将从该设备启动。

---

## 12. 启动维护管理器

**菜单路径：** 主菜单 → Boot Maintenance Manager

### 12.1. 说明

启动维护管理器提供高级启动选项管理功能，包括：

- 添加/删除启动选项
- 修改启动选项顺序
- 设置启动超时时间
- 配置控制台设备
- 管理驱动程序选项

---

## 13. 键盘操作说明

### 13.1. 基本操作

| 按键 | 功能 |
|------|------|
| **↑↓ 方向键** | 在菜单项之间上下移动 |
| **←→ 方向键** | 在不同页面间左右切换（如有） |
| **Enter** | 进入子菜单或修改选项 |
| **ESC** | 返回上级菜单或取消当前操作 |
| **+/- 键** | 增加或减少数值 |
| **空格键** | 选择或取消选择（用于多选项） |

### 13.2. 功能键

| 功能键 | 功能 |
|--------|------|
| **F9** | 加载默认设置（恢复出厂设置） |
| **F10** | 保存设置并退出BIOS |

### 13.3. 修改配置的一般步骤

1. 使用↑↓方向键选择要修改的配置项
2. 按Enter键进入编辑模式
3. 根据配置项类型进行修改：
   - **数值型**：直接输入数字或使用+/-键调整
   - **选项型**：使用↑↓键选择不同选项
   - **文本型**：直接输入文本内容
4. 按Enter键确认修改
5. 按F10保存并退出，或按ESC返回继续修改

---

## 14. 注意事项

### 14.1. 安全警告

**重要提示：**

1. **修改BIOS设置可能影响系统稳定性**
   - 不正确的设置可能导致系统无法启动
   - 建议在修改前记录当前设置

2. **CPU频率和电压调整**
   - 过高的频率或电压可能损坏硬件
   - 过低的电压可能导致系统不稳定
   - 请根据CPU规格谨慎调整

3. **内存频率设置**
   - 确保内存条支持所选频率
   - 不支持的频率可能导致系统无法启动

4. **PCIe配置**
   - 不正确的PCIe通道分配可能导致设备无法识别
   - 修改前请了解插卡需求

### 14.2. 故障恢复

如果修改BIOS设置后系统无法正常启动：

1. **方法一：加载默认设置**
   - 进入BIOS设置界面
   - 按F9键加载默认设置
   - 按F10保存并退出

2. **方法二：重刷BIOS固件**
   - 登录BMC网页
   - 找到 **Operation** -> **Firmware**
   - 选择 **Update firmware** -> **Update first flash image**选项，点击 **ADD file** 按钮选择从原厂获取的BIOS固件（.tar格式）
   - 点击 **Start update**按钮
   - 重新开机进入BIOS

3. **方法三：联系技术支持**
   - 如果以上方法无效，请联系进迭时空获取技术支持

### 14.3. 最佳实践

1. **定期备份BIOS设置**
   - 记录重要的配置参数
   - 拍照保存当前设置

2. **逐项修改并测试**
   - 每次只修改一个设置
   - 测试稳定后再进行下一项修改

3. **了解修改影响**
   - 修改前阅读相关说明
   - 不确定的选项请勿随意修改

4. **注意重启要求**
   - 某些设置需要重启后才能生效
   - 修改后请按提示重启系统

---

## 附录：术语表

| 术语 | 全称 | 说明 |
|------|------|------|
| **BIOS** | Basic Input/Output System | 基本输入输出系统 |
| **UEFI** | Unified Extensible Firmware Interface | 统一可扩展固件接口 |
| **BMC** | Baseboard Management Controller | 基板管理控制器 |
| **IPMI** | Intelligent Platform Management Interface | 智能平台管理接口 |
| **PXE** | Preboot Execution Environment | 预启动执行环境 |
| **ACPI** | Advanced Configuration and Power Interface | 高级配置与电源接口 |
| **PCIe** | Peripheral Component Interconnect Express | 外围组件互连高速接口 |
| **IOMMU** | Input-Output Memory Management Unit | 输入输出内存管理单元 |
| **SOL** | Serial Over LAN | 串口重定向到网络 |
| **NCSI** | Network Controller Sideband Interface | 网络控制器边带接口 |
| **CPPC** | Collaborative Processor Performance Control | 协作处理器性能控制 |
| **NOC** | Network on Chip | 片上网络 |
| **FRB2** | Fault Resilient Boot | 容错启动 |
| **KCS** | Keyboard Controller Style | 键盘控制器风格接口 |
| **DHCP** | Dynamic Host Configuration Protocol | 动态主机配置协议 |



