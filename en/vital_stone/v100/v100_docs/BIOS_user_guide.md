---
title: SpacemiT BIOS User Guide
sidebar_position: 6
---

# SpacemiT BIOS User Guide

## 1. Overview

The SpacemiT BIOS Setup Utility is a UEFI-based system configuration tool that enables users to view system information and configure hardware parameters. This manual describes all menu entries and configuration options in the BIOS Setup interface.

### 1.1. Key Features

- View system hardware information (CPU, memory, disks, and so on)
- Configure boot options and boot order
- Configure network stack parameters
- Adjust CPU frequency and voltage
- Configure PCIe lanes
- Manage BMC settings

---

## 2. Entering BIOS Setup

### 2.1. Procedure

1. Power on or restart the system.
2. Press `F2` or `ESC` during Power-On Self-Test (POST).
3. The system enters the BIOS Setup Utility main screen.

> **Tip:** During boot, the screen displays "Press `F2` or `Esc` to Setup".

---

## 3. Main Menu

### 3.1. Screen Layout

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

### 3.2. Main Menu Entries

#### 3.2.1. Configuration Menus (Display Order)

1. **System Information** - View detailed system hardware and firmware information.
2. **Boot Manager Configuration** - Configure boot options and boot order.
3. **BMC Configuration** - Configure BMC (Baseboard Management Controller) settings.
4. **Network Stack Configuration** - Configure UEFI network stack settings.
5. **Chipset Configuration** - Configure chipset-related settings.
6. **ACPI Configuration** - Configure ACPI-related settings.
7. **Device Manager** - Manage system devices.
8. **Boot Manager** - Select a boot device.
9. **Boot Maintenance Manager** - Manage boot maintenance settings.

#### 3.2.2. System Settings

- **Select Language** - Select the BIOS interface language (default: English).
- **System Date** - Display and change the system date (format: MM/DD/YYYY).
- **System Time** - Display and change the system time (24-hour format: HH:MM:SS).

#### 3.2.3. Right-side Help Area

When the cursor is on a menu entry, a brief description of that entry appears on the right. For example:
- System Information: "Display system informations."

#### 3.2.4. Bottom Shortcut Keys

- **^v (Up/Down arrows)** - Move the cursor up or down between menu entries.
- **Enter** - Open the selected menu entry.
- **Esc** - Exit the current menu or return to the parent menu.
- **F9** - Restore default settings (Reset to Defaults).
- **F10** - Save settings and exit (Save).

---

## 4. System Information

**Menu Path:** Main Menu -> System Information

### 4.1. Main Screen

```
/------------------------------------------------------------------------------\
|                            System Information                                |
\------------------------------------------------------------------------------/
                                                                                
 BIOS Information                                                               
 ------------------------------------------------------------------------      
 BIOS Vendor              SpacemiT                                              
 BIOS Version             1.0.0                                                 
 BIOS Release Date        05/15/2026                                            
                                                                                
 Product Information                                                            
 ------------------------------------------------------------------------      
 Manufacturer             SpacemiT Co., Ltd.                                    
 Product Name             K1 Matrix Server                                      
 Serial Number            SN123456789                                           
 UUID                     12345678-1234-1234-1234-123456789ABC                  
                                                                                
 Board Information                                                              
 ------------------------------------------------------------------------      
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

### 4.2. Information Description

#### 4.2.1. BIOS Information

All entries are read-only and display current BIOS firmware information:

- **BIOS Vendor** - BIOS vendor name.
- **BIOS Version** - Current BIOS version.
- **BIOS Release Date** - BIOS release date.

#### 4.2.2. Product Information

All entries are read-only and display product hardware information:

- **Manufacturer** - Product manufacturer.
- **Product Name** - Product model name.
- **Serial Number** - Product serial number.
- **UUID** - System unique identifier (Universally Unique Identifier).

#### 4.2.3. Board Information

All entries are read-only and display board information:

- **Board Name** - Board name.
- **Board Version** - Board version.

### 4.3. Submenus

#### 4.3.1. CPU Information

**Menu Path:** Main Menu -> System Information -> CPU Information

Displays detailed processor information (generated dynamically and listed separately for each CPU socket):
- Manufacturer
- Version
- Family
- CPU Type (for example, X100 / KHM-V2)
- Current Speed
- Max Speed
- Core Count
- Active / Total Cores
- L1 Instruction Cache / L1 Data Cache
- L2 Cache
- L3 Cache
- MMU (MMU information)

> **Note:** Entries on the CPU information page are generated dynamically. When the hardware does not provide the corresponding SMBIOS data, some entries may display "To Be Filled By O.E.M." or "Unknown".

#### 4.3.2. Memory Information

**Menu Path:** Main Menu -> System Information -> Memory Information

Displays detailed memory information:

**Summary Information:**
- Total Size
- Current Speed

**Detailed Information for Each DIMM (generated dynamically):**
- Manufacturer
- Serial Number
- Part Number
- Type (for example, DDR4/DDR5)
- Size
- Max Speed
- Rank (number of ranks)

#### 4.3.3. Disk Information

**Menu Path:** Main Menu -> System Information -> Disk Information

Displays detailed information for all storage devices (generated dynamically):
- Disk model
- Capacity
- Interface type (SATA/NVMe/SAS)
- Serial number

If no storage device is detected, this page displays "No disks on the system".

> **Note:** All content on the System Information page is read-only and cannot be modified.

---

## 5. Boot Manager Configuration

**Menu Path:** Main Menu -> Boot Manager Configuration

### 5.1. Screen Layout

```
/------------------------------------------------------------------------------\
|                       Boot Manager Configuration                             |
\------------------------------------------------------------------------------/
                                                                                
 Setup Prompt Timeout     [10]                                                  
 Quiet Boot               [Enabled]                                             
                                                                                
 Set Boot Options                                                               
 ------------------------------------------------------------------------      
                                                                                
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

### 5.2. Configuration Entries

#### 5.2.1. Setup Prompt Timeout
- **Range:** 0 - 65535 seconds
- **Default:** 10
- **Description:** Time allowed to press a key to enter BIOS Setup. 0 starts boot immediately without waiting; 65535 (0xFFFF) waits indefinitely.

#### 5.2.2. Quiet Boot
- **Options:** Disabled / Enabled
- **Default:** Enabled
- **Description:** Enable or disable quiet boot.
	- **Disabled:** Display detailed boot information.
	- **Enabled:** Display the simplified boot screen (Quiet Boot screen).

### 5.3. Boot Category Description

| Boot Category | Description | Use Case |
|----------|------|----------|
| **HDD** | Hard disk boot; includes all SATA/SAS/NVMe hard disks and SSDs. | Typically used to install an operating system. |
| **CDROM/DVDROM** | Optical drive boot; includes all optical drives. | Typically used for installation media. |
| **PXE** | Network boot from a PXE server. | Requires Network Stack to be enabled; used for mass deployment. |
| **USB** | USB device boot; includes USB storage devices. | Commonly used for system installation or recovery. |
| **Other** | Other types of boot devices, such as UEFI Shell. | Special-purpose use. |

> **Notes:**
> - **Change Boot Category** adjusts the relative priority of the five boot categories (HDD / CDROM / PXE / USB / Other).
> - The **Change xxx Boot Priority** submenus adjust the order of specific boot entries within a category.
> - At every boot, Boot Manager refreshes the boot-entry list: it verifies that OS loaders exist, removes stale entries that reference non-existent files, and provides compatibility handling for UEFI short-form device paths.

### 5.4. Recommended Settings

- **Production servers:** Set a longer timeout (10-30 seconds) to facilitate troubleshooting.
- **Desktop systems:** Set a shorter timeout (3-5 seconds) to accelerate boot.
- **Debug environments:** Disable Quiet Boot to view detailed information.
- **Production environments:** Enable Quiet Boot for a better user experience.

---

## 6. BMC Configuration

**Menu Path:** Main Menu -> BMC Configuration

### 6.1. Main Screen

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

> **Display Condition:** `BMC Dedicated LAN MAC Address` is displayed only when a dedicated BMC LAN port exists. If only a shared port (NCSI) is detected, this entry is automatically hidden.

### 6.2. Configuration Entries

#### 6.2.1. Firmware Revision (Read-Only)
- **Description:** Displays the BMC firmware version.

#### 6.2.2. IPMI Version (Read-Only)
- **Description:** Displays the IPMI protocol version.

#### 6.2.3. IPMI Interface Type (Read-Only)
- **Description:** Displays the IPMI interface type.
- **Possible Values:** KCS / SMIC / BT / SSIF

#### 6.2.4. Self Test Result (Read-Only)
- **Description:** Displays the BMC self-test result.
- **Possible Values:** Passed / Error / Not implemented / Fatal hardware error

#### 6.2.5. BMC Dedicated LAN MAC Address (Read-Only)
- **Description:** Displays the MAC address of the dedicated BMC LAN port.
- **Display Condition:** Displayed only when a dedicated BMC LAN port exists.

#### 6.2.6. Serial Over Lan
- **Options:** Disabled / Enabled
- **Default:** Enabled
- **Description:** Enable or disable Serial over LAN (SOL).

#### 6.2.7. Restore AC power loss
- **Options:** Power Off / Power On / Last State
- **Default:** Power On
- **Description:** Sets the system state when AC power is restored after a power loss.
	- **Power Off:** Remain powered off.
	- **Power On:** Power on automatically.
	- **Last State:** Restore the state before power loss.

### 6.3. BMC Watchdog Timer Configuration

**Menu Path:** Main Menu -> BMC Configuration -> BMC Watchdog Timer Configuration

#### 6.3.1. Screen Layout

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

> **Note:** The Timeout and Action lines are displayed only when the corresponding Watchdog Timer is set to Enabled. When enabled, the interface expands as follows:

```
 BIOS FRB2 Watchdog Timer         [Enabled]                                     
	 BIOS FRB2 Watchdog Timer Timeout  [20]                                       
	 BIOS FRB2 Watchdog Timer Action   [No Action]                                
                                                                                
 OS Load Watchdog Timer           [Enabled]                                     
	 OS Load Watchdog Timer Timeout    [10]                                       
	 OS Load Watchdog Timer Action     [No Action]                                
```

#### 6.3.2. Configuration Entries

##### 6.3.2.1. BIOS FRB2 Watchdog Timer
- **Options:** Disabled / Enabled
- **Default:** Disabled
- **Description:** Enable or disable the BIOS FRB2 (Fault Resilient Boot) watchdog timer.

##### 6.3.2.2. BIOS FRB2 Watchdog Timer Timeout
- **Range:** 1 - 100 minutes
- **Default:** 20
- **Description:** Sets the BIOS FRB2 watchdog timeout.
- **Display Condition:** Displayed only when BIOS FRB2 Watchdog Timer is enabled.

##### 6.3.2.3. BIOS FRB2 Watchdog Timer Action
- **Options:** No Action / Hard Reset / Power Down / Power Cycle
- **Default:** No Action
- **Description:** Selects the action performed when the watchdog times out.
- **Display Condition:** Displayed only when BIOS FRB2 Watchdog Timer is enabled.

##### 6.3.2.4. OS Load Watchdog Timer
- **Options:** Disabled / Enabled
- **Default:** Disabled (determined by `PcdBmcConfigOsLoadWdtEnableDefault`)
- **Description:** Enable or disable the OS-load watchdog timer.

##### 6.3.2.5. OS Load Watchdog Timer Timeout
- **Range:** 1 - 100 minutes
- **Default:** 10
- **Description:** Sets the OS-load watchdog timeout.
- **Display Condition:** Displayed only when OS Load Watchdog Timer is enabled.

##### 6.3.2.6. OS Load Watchdog Timer Action
- **Options:** No Action / Hard Reset / Power Down / Power Cycle
- **Default:** No Action
- **Description:** Selects the action performed when the watchdog times out.
- **Display Condition:** Displayed only when OS Load Watchdog Timer is enabled.

> **Note:** Watchdog timers monitor the system boot process. If the system does not boot successfully within the configured time, the specified recovery action is performed.

### 6.4. BMC Network Configuration

**Menu Path:** Main Menu -> BMC Configuration -> BMC Network Configuration

#### 6.4.1. Screen Layout

```
/------------------------------------------------------------------------------\
|                        BMC Network Configuration                             |
\------------------------------------------------------------------------------/
                                                                                
 Dedicated Network Configuration                                                
 ------------------------------------------------------------------------      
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
 ------------------------------------------------------------------------      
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

> **Display Conditions:**
> - The entire `Dedicated Network Configuration` section is displayed only when a dedicated BMC LAN port is detected.
> - The entire `NCSI Network Configuration` section is displayed only when a shared (NCSI) LAN port is detected.
> - IPv4-related entries are hidden when IP Mode is `IPv6`; IPv6-related entries are hidden when IP Mode is `IPv4`.
> - In Static mode, the three IP parameters are editable strings. In DHCP mode, they are grayed out and provided for viewing only.

#### 6.4.2. Configuration Entries
Dedicated Network Configuration (dedicated LAN port configuration)

##### 6.4.2.1. IP Mode
- **Options:** IPv4 / IPv6 / IPv4 & IPv6
- **Default:** IPv4 & IPv6
- **Description:** Selects the IP protocol mode.

##### 6.4.2.2. IPv4 Source
- **Options:** Static / DHCP
- **Default:** DHCP
- **Description:** Selects the IPv4 address acquisition method.
	- **Static:** Configure IP parameters manually.
	- **DHCP:** Obtain IP parameters automatically.
- **Display Condition:** Displayed only when IP Mode is `IPv4` or `IPv4 & IPv6`.

##### 6.4.2.3. IPv4 Address
- **Format:** xxx.xxx.xxx.xxx (7-15 characters)
- **Description:** View and configure the IPv4 address (editable only in Static mode).

##### 6.4.2.4. IPv4 Subnet Mask Address
- **Format:** xxx.xxx.xxx.xxx (7-15 characters)
- **Description:** View and configure the IPv4 subnet mask (editable only in Static mode).

##### 6.4.2.5. IPv4 Gateway Address
- **Format:** xxx.xxx.xxx.xxx (7-15 characters)
- **Description:** View and configure the IPv4 gateway address (editable only in Static mode).

##### 6.4.2.6. IPv6 Source
- **Options:** Static / DHCP
- **Default:** DHCP
- **Description:** Selects the IPv6 address acquisition method.
- **Display Condition:** Displayed only when IP Mode is `IPv6` or `IPv4 & IPv6`.

##### 6.4.2.7. IPv6 Address
- **Format:** IPv6 string (2-40 characters)
- **Description:** View and configure the IPv6 address (editable only in Static mode).

##### 6.4.2.8. IPv6 Gateway Address
- **Format:** IPv6 string (2-40 characters)
- **Description:** View and configure the IPv6 gateway address (displayed and editable only when IPv6 Source is Static; hidden in DHCP mode).

##### 6.4.2.9. IPv6 Prefix Length
- **Range:** 0 - 128
- **Default:** 0
- **Description:** View and configure the IPv6 prefix length (editable only in Static mode).

##### 6.4.2.10. NCSI Network Configuration (shared LAN port configuration)

Configuration entries are identical to those for Dedicated Network Configuration, including all IPv4/IPv6 fields and display conditions, but apply to the physical LAN port shared with the host through the NCSI (Network Controller Sideband Interface) protocol.

> **Notes:**
> - **Dedicated Network:** Dedicated BMC LAN-port configuration using an independent physical port.
> - **NCSI Network:** Shared LAN-port configuration that shares a physical port with the host.
> - Whether the two port sections appear is determined entirely by the LAN ports visible in the actual hardware. BIOS automatically hides sections for absent ports.

---

## 7. Network Stack Configuration

**Menu Path:** Main Menu -> Network Stack Configuration

### 7.1. Screen Layout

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

### 7.2. Configuration Entries

#### 7.2.1. Network Stack
- **Options:** Disabled / Enabled
- **Default:** Enabled (overridden to TRUE on K1matrix EVB/FPGA platforms by `PcdNetworkStackConfigEnabledDefault`; the generic default is Disabled)
- **Description:** Enable or disable UEFI network stack support. When disabled, all network boot capabilities are unavailable.
- **Note:** A restart is required for changes to take effect.

#### 7.2.2. IPv4 PXE Support
- **Options:** Disabled / Enabled
- **Default:** Disabled (determined by `PcdNetworkStackConfigIpv4PxeSupportDefault`, currently FALSE)
- **Description:** Enable or disable UEFI IPv4 PXE support for PXE boot over IPv4 networks.
- **Display Condition:** Displayed only when Network Stack is enabled.

#### 7.2.3. IPv6 PXE Support
- **Options:** Disabled / Enabled
- **Default:** Disabled (determined by `PcdNetworkStackConfigIpv6PxeSupportDefault`, currently FALSE)
- **Description:** Enable or disable UEFI IPv6 PXE support for PXE boot in IPv6 network environments.
- **Display Condition:** Displayed only when Network Stack is enabled.

#### 7.2.4. IPv4 HTTP Support
- **Options:** Disabled / Enabled
- **Default:** Disabled (determined by `PcdNetworkStackConfigIpv4HttpSupportDefault`, currently FALSE)
- **Description:** Enable or disable UEFI IPv4 HTTP support for downloading boot images through HTTP.
- **Display Condition:** Displayed only when Network Stack is enabled.

#### 7.2.5. IPv6 HTTP Support
- **Options:** Disabled / Enabled
- **Default:** Disabled (determined by `PcdNetworkStackConfigIpv6HttpSupportDefault`, currently FALSE)
- **Description:** Enable or disable UEFI IPv6 HTTP support for HTTP boot on IPv6 networks.
- **Display Condition:** Displayed only when Network Stack is enabled.

### 7.3. Recommended Settings

- **Desktop environments:** Disable Network Stack when network boot is not needed to accelerate boot.
- **Server environments:** Enable IPv4 PXE for mass OS deployment.
- **Data centers:** Select IPv4 or IPv6 support according to the network architecture.
- **Cloud environments:** HTTP support is recommended.

---

## 8. Chipset Configuration

**Menu Path:** Main Menu -> Chipset Configuration

### 8.1. Main Screen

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

### 8.2. CPU Configuration

**Menu Path:** Main Menu -> Chipset Configuration -> CPU Configuration

#### 8.2.1. Screen Layout

When CPPC is enabled (default):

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

When CPPC is disabled, the CPU Frequency and CPU Voltage entries are additionally displayed:

```
 Active Cores             [All Cores]                                           
 CPPC                     [Disabled]                                            
 CPU Frequency            [Auto]                                                
 CPU Voltage              [Auto]                                                
 NOC Frequency            [Auto]                                                
```

#### 8.2.2. Configuration Entries

##### 8.2.2.1. Active Cores
- **Options:** All Cores / X100 Cores / KHM-V2 Cores
- **Default:** All Cores
- **Description:** Selects the active CPU-core combination.
	- **All Cores:** Activates both X100 and KHM-V2 cores.
	- **X100 Cores:** Activates only X100 cores (high-frequency cores) and unlocks the higher 2130MHz / 2420MHz frequency settings.
	- **KHM-V2 Cores:** Activates only KHM-V2 cores.

##### 8.2.2.2. CPPC
- **Options:** Disabled / Enabled
- **Default:** Disabled
- **Description:** Enable or disable CPPC (Collaborative Processor Performance Control).
- **Effect:** When CPPC is enabled, CPU frequency and voltage are automatically scheduled by CPPC, and BIOS no longer displays `CPU Frequency` or `CPU Voltage`. To specify frequency or voltage manually, first set CPPC to Disabled.

##### 8.2.2.3. CPU Frequency
- **Options:** Auto / 1400MHz / 1650MHz / 1800MHz / 2100MHz / 2130MHz / 2420MHz
- **Default:** Auto
- **Description:** Selects the CPU operating frequency.
- **Display Conditions:**
	- Displayed only when CPPC = Disabled.
	- 2130MHz and 2420MHz are available only when Active Cores = X100 Cores.

##### 8.2.2.4. CPU Voltage
- **Options:** Auto / 800mV / 900mV / 1000mV / 1020mV
- **Default:** Auto
- **Description:** Selects the CPU operating voltage.
- **Display Condition:** Displayed only when CPPC = Disabled.

##### 8.2.2.5. NOC Frequency
- **Options:** Auto / 900MHz / 1100MHz / 1200MHz
- **Default:** Auto
- **Description:** Selects the NOC (Network on Chip) frequency.

> **Warning:** Changing CPU frequency or voltage can affect system stability and power consumption. `Auto` lets firmware select the optimal value based on load and core configuration and is recommended. Switch to a fixed setting only for debugging or to meet a customized power/performance target.

### 8.3. Memory Configuration

**Menu Path:** Main Menu -> Chipset Configuration -> Memory Configuration

#### 8.3.1. Screen Layout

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

#### 8.3.2. Configuration Entries

##### 8.3.2.1. Memory Frequency
- **Options:** Auto / 3200MHz / 4000MHz / 4400MHz / 4800MHz
- **Default:** Auto
- **Description:** Selects the memory operating frequency. With `Auto`, BIOS automatically negotiates the memory frequency according to SPD. Before selecting a fixed setting, verify that all DIMMs support the target frequency; otherwise, the system might fail to boot.

### 8.4. PCIe Configuration

**Menu Path:** Main Menu -> Chipset Configuration -> PCIe Configuration

#### 8.4.1. Main Screen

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

> **Display Condition:** `CPU1 PCIe Configuration` is displayed only when a second CPU socket is present. It is hidden on single-socket platforms.

#### 8.4.2. CPU0 / CPU1 PCIe Configuration (PCIe Configuration Per CPU)

**Menu Path:** Main Menu -> Chipset Configuration -> PCIe Configuration -> CPU0 / CPU1 PCIe Configuration

Each CPU provides 12 PCIe ports (Port 0 through Port 11), divided into four PCIe Subs of three ports each:

| Sub | Included Ports | CPU0 (Socket0) | CPU1 (Socket1) |
|-----|-----------|-----------------|-----------------|
| Sub0 | Port 0 ~ 2 | Fixed `x2x1x1` (grayed out; not configurable) | Fixed `x2x1x1` (grayed out; not configurable) |
| Sub1 | Port 3 ~ 5 | Auto / x16 / x8x8 / x8x4x4 selectable; default Auto | Auto / x16 / x8x8 / x8x4x4 selectable; default Auto |
| Sub2 | Port 6 ~ 8 | Auto / x16 / x8x8 / x8x4x4 selectable; default Auto | Fixed `x8x8` (grayed out; not configurable) |
| Sub3 | Port 9 ~ 11 | Fixed `x8x8` (grayed out; not configurable) | Auto / x16 / x8x8 / x8x4x4 selectable; default Auto |

> **Note:** CPU0 Sub3 and CPU1 Sub2 widths are locked to `x8x8` due to the chip C2C interconnect design.

##### 8.4.2.1. Screen Layout (CPU0 Example)

```
/------------------------------------------------------------------------------\
|                       CPU0 PCIe Configuration                                |
\------------------------------------------------------------------------------/
                                                                                
 PCIe Sub0 Width          [x2x1x1]            (grayed out)                     
 PCIe Sub1 Width          [Auto]                                                
 PCIe Sub2 Width          [Auto]                                                
 PCIe Sub3 Width          [x8x8]              (grayed out)                     
                                                                                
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

##### 8.4.2.2. Sub Width Configuration Entries

###### PCIe Sub0 Width
- **Options:** `x2x1x1` (grayed out; fixed)
- **Description:** Configures lane-width allocation for PCIe Sub0 (Port 0 ~ 2). Current hardware fixes this setting to `x2x1x1`.

###### PCIe Sub1 Width
- **Options:** Auto / x16 / x8x8 / x8x4x4
- **Default:** Auto
- **Description:** Configures lane-width allocation for PCIe Sub1 (Port 3 ~ 5).

###### PCIe Sub2 Width
- **CPU0:** Auto / x16 / x8x8 / x8x4x4; default Auto
- **CPU1:** Fixed `x8x8` (grayed out; not configurable)
- **Description:** Configures lane-width allocation for PCIe Sub2 (Port 6 ~ 8).

###### PCIe Sub3 Width
- **CPU0:** Fixed `x8x8` (grayed out; not configurable)
- **CPU1:** Auto / x16 / x8x8 / x8x4x4; default Auto
- **Description:** Configures lane-width allocation for PCIe Sub3 (Port 9 ~ 11).

> **Hiding Behavior:**
> - When all three ports in a Sub are physically absent, the corresponding `PCIe SubX Width` line is automatically hidden.
> - When a port is permanently disabled by eFuse programming, its submenu entry is hidden and replaced by the following read-only message: `CPU<n> PCIe Port <m> eFuse disabled`.
> - Reserved for C2C interconnect, **CPU0 PCIe Port 10** and **CPU1 PCIe Port 7** are always forcibly hidden, even when physically present.

#### 8.4.3. CPU0 / CPU1 PCIe Port X (Configuration Per PCIe Port)

**Menu Path:** Main Menu -> Chipset Configuration -> PCIe Configuration -> CPU0/CPU1 PCIe Configuration -> CPU0/CPU1 PCIe Port X

Each PCIe port has an independent submenu for viewing link status and configuring port enablement and speed.

##### 8.4.3.1. Screen Layout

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

##### 8.4.3.2. Configuration Entries

###### PCIe Link Width (Read-Only)
- **Description:** Displays the current actual link width for the port (read dynamically from registers). Displays `N/A` when the port is not linked.

###### PCIe Link Speed (Read-Only)
- **Description:** Displays the current actual link speed (for example, `Gen1` through `Gen5`, read dynamically). Displays `N/A` when the port is not linked.

###### PCIe Port
- **Options:** Disabled / Enabled
- **Description:** Enable or disable this PCIe port. When disabled, the port is not initialized at the next reboot.
- **Note:** Re-enabling the port through this menu restores use of the port.

###### PCIe Speed
- **Options:** Auto / Gen1 / Gen2 / Gen3 / Gen4 / Gen5
- **Default:** Auto
- **Description:** Limits the maximum negotiated speed for this PCIe port.
	- **Auto:** Negotiate automatically according to device capabilities.
	- **Gen1 ~ Gen5:** Lock the maximum speed to the corresponding generation for compatibility debugging.

> **Note:** PCIe lane width (Sub Width) determines the maximum number of lanes available to each slot; PCIe Speed determines the maximum generation of each port. Configure these settings according to the installed expansion-card requirements.

### 8.5. MISC Configuration

**Menu Path:** Main Menu -> Chipset Configuration -> MISC Configuration

#### 8.5.1. Screen Layout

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

#### 8.5.2. Configuration Entries

##### 8.5.2.1. IOMMU
- **Options:** Disabled / Enabled
- **Default:** Disabled
- **Description:** Enable or disable IOMMU (Input-Output Memory Management Unit). IOMMU supports device passthrough and DMA protection in virtualized environments.
- **Platform Status:** IOMMU is temporarily disabled on the current V100 EVB platform because the current operating system IOMMU driver has not been formally released. It will be enabled by default again after hardware/software validation is complete.

---

## 9. ACPI Configuration

**Menu Path:** Main Menu -> ACPI Configuration

### 9.1. Screen Layout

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

### 9.2. Configuration Entries

#### 9.2.1. O/S Hardware Description
- **Options:** Device Tree / ACPI
- **Default:** ACPI
- **Description:** Selects the hardware description method provided to the operating system.
	- **Device Tree:** Describes hardware through a device tree; commonly used by embedded Linux systems.
	- **ACPI:** Describes hardware through ACPI tables; commonly used by standard server operating systems.

> **Note:** Different operating systems may require different hardware description methods. Select the appropriate option for the operating system in use. A restart is required for changes to take effect.

---

## 10. Device Manager

**Menu Path:** Main Menu -> Device Manager

### 10.1. Description

Device Manager is used to view and manage various devices in the system. Its content is generated dynamically according to the system hardware configuration and may include:

- Network device configuration
- Storage controller settings
- USB controller settings
- Other PCI/PCIe devices

---

## 11. Boot Manager

**Menu Path:** Main Menu -> Boot Manager

### 11.1. Description

Boot Manager is used to select the device to use for the current boot. The interface lists all available boot devices, including:

- Hard disks (SATA/SAS/NVMe)
- USB storage devices
- Optical drives
- Network boot (PXE)
- UEFI Shell

After a device is selected, the system boots from that device.

---

## 12. Boot Maintenance Manager

**Menu Path:** Main Menu -> Boot Maintenance Manager

### 12.1. Description

Boot Maintenance Manager provides advanced boot-option management functions, including:

- Add or delete boot options
- Change boot-option order
- Set boot timeout
- Configure console devices
- Manage driver options

---

## 13. Keyboard Operations

### 13.1. Basic Operations

| Key | Function |
|------|------|
| **Up/Down Arrow Keys** | Move up or down between menu entries. |
| **Left/Right Arrow Keys** | Switch left or right between pages, if available. |
| **Enter** | Open a submenu or change an option. |
| **ESC** | Return to the parent menu or cancel the current operation. |
| **+/- Keys** | Increase or decrease a numeric value. |
| **Spacebar** | Select or clear a selection (for multi-select options). |

### 13.2. Function Keys

| Function Key | Function |
|--------|------|
| **F9** | Load default settings (restore factory defaults). |
| **F10** | Save settings and exit BIOS. |

### 13.3. General Procedure for Changing a Configuration

1. Use the Up/Down arrow keys to select the configuration entry to change.
2. Press Enter to enter edit mode.
3. Modify the entry according to its type:
	 - **Numeric:** Enter a number directly or adjust it using the +/- keys.
	 - **Option:** Use the Up/Down arrow keys to select a different option.
	 - **Text:** Enter text directly.
4. Press Enter to confirm the change.
5. Press F10 to save and exit, or press ESC to return and continue making changes.

---

## 14. Precautions

### 14.1. Safety Warnings

**Important:**

1. **Changing BIOS settings can affect system stability.**
	 - Incorrect settings can prevent the system from booting.
	 - Record current settings before making changes.

2. **CPU frequency and voltage adjustments**
	 - Excessive frequency or voltage can damage hardware.
	 - Insufficient voltage can cause system instability.
	 - Adjust carefully according to CPU specifications.

3. **Memory frequency settings**
	 - Ensure that the DIMMs support the selected frequency.
	 - Unsupported frequencies can prevent the system from booting.

4. **PCIe configuration**
	 - Incorrect PCIe lane allocation can prevent device detection.
	 - Understand expansion-card requirements before making changes.

### 14.2. Failure Recovery

If the system does not boot correctly after BIOS settings have been changed:

1. **Method 1: Load Default Settings**
	 - Enter the BIOS Setup interface.
	 - Press F9 to load default settings.
	 - Press F10 to save and exit.

2. **Method 2: Reflash BIOS Firmware**
	 - Log in to the BMC web interface.
	 - Go to **Operation** -> **Firmware**.
	 - Select **Update firmware** -> **Update first flash image**, then click **ADD file** and select the BIOS firmware obtained from the manufacturer (in `.tar` format).
	 - Click **Start update**.
	 - Restart the system and enter BIOS.

3. **Method 3: Contact Technical Support**
	 - If the preceding methods are ineffective, contact SpacemiT for technical support.

### 14.3. Best Practices

1. **Back up BIOS settings regularly.**
	 - Record important configuration parameters.
	 - Take and retain photos of current settings.

2. **Change and test one setting at a time.**
	 - Change only one setting per iteration.
	 - Proceed to the next setting after confirming stability.

3. **Understand the effect of each change.**
	 - Read the relevant documentation before changing a setting.
	 - Do not change options whose purpose is uncertain.

4. **Observe restart requirements.**
	 - Some settings take effect only after restart.
	 - Restart the system as prompted after making changes.

---

## Appendix: Glossary

| Term | Full Name | Description |
|------|------|------|
| **BIOS** | Basic Input/Output System | Basic input/output system |
| **UEFI** | Unified Extensible Firmware Interface | Unified extensible firmware interface |
| **BMC** | Baseboard Management Controller | Baseboard management controller |
| **IPMI** | Intelligent Platform Management Interface | Intelligent platform management interface |
| **PXE** | Preboot Execution Environment | Preboot execution environment |
| **ACPI** | Advanced Configuration and Power Interface | Advanced configuration and power interface |
| **PCIe** | Peripheral Component Interconnect Express | High-speed peripheral component interconnect interface |
| **IOMMU** | Input-Output Memory Management Unit | Input-output memory management unit |
| **SOL** | Serial Over LAN | Serial redirection over LAN |
| **NCSI** | Network Controller Sideband Interface | Network controller sideband interface |
| **CPPC** | Collaborative Processor Performance Control | Collaborative processor performance control |
| **NOC** | Network on Chip | Network on chip |
| **FRB2** | Fault Resilient Boot | Fault resilient boot |
| **KCS** | Keyboard Controller Style | Keyboard controller-style interface |
| **DHCP** | Dynamic Host Configuration Protocol | Dynamic host configuration protocol |


