---
title: Capsule 用户指南 - 固件升级
sidebar_position: 5
---

# Capsule 用户指南 - 固件升级


## 1. 功能简介

Capsule 固件升级功能允许用户通过 BIOS Setup 界面，使用**统一的升级包文件**（`.cap`）对系统固件进行在线升级。v2.0 版本引入了**运行时策略选择**，用户在 BIOS Setup 中选择升级范围和配置处理方式，无需区分多个升级包文件。

### 1.1. v2.0 相比 v1.0 的改进

| 项目 | v1.0 | v2.0 |
|------|------|------|
| 升级包数量 | 4 个（按策略区分） | 1 个（统一包） |
| 策略选择方式 | 选择不同的 `.cap` 文件 | BIOS Setup UI 下拉菜单 |
| 用户操作复杂度 | 需要理解文件名含义 | 界面直观选择 |
| 发布流程 | 构建 4 个 capsule | 构建 1 个 capsule |

---

## 2. 使用前准备

1. 从官方渠道获取适用于本平台的固件升级包文件（`.cap` 格式），v2.0 只需一个文件。
2. 将升级包文件存放到 U 盘或其他可被 BIOS 识别的存储设备中。
3. 确保系统已接通稳定电源，**升级过程中断电会导致固件损坏**。

---

## 3. 操作步骤

### 3.1. 第一步：进入 BIOS Setup

开机时按下 `F2` 或 `Esc` 进入 BIOS Setup 界面。

### 3.2. 第二步：进入 Firmware Update 菜单

在主界面找到并进入 `Firmware Update`：

```
/------------------------------------------------------------------------------\
|                             BIOS Setup Utility                               |
\------------------------------------------------------------------------------/

                                                         View and Update
 > System Information                                    firmware
 > Boot Manager Configuration
 > BMC Configuration
 > Network Stack Configuration
 > Chipset Configuration
 > ACPI Configuration
 > Firmware Update
 > Device Manager
 > Boot Manager
 > Boot Maintenance Manager

   Select Language            <English>

/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

### 3.3. 第三步：选择升级策略

进入 Firmware Update 菜单后，可以看到两个配置选项：

```
/------------------------------------------------------------------------------\
|                               Firmware Update                                |
\------------------------------------------------------------------------------/

   Update Options                                        Keep Current
   Update Scope               <Full System>              Settings: Preserve
   BIOS Settings              <Keep Current Settings>    boot order and
                                                         configurations
 > Select Capsule File and Update                        Reset to Defaults:
                                                         Restore factory
                                                         settings




/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

**Update Scope（升级范围）：**

- **Full System**：升级所有固件组件（引导程序 + DDR 训练固件 + 主固件）
- **BIOS Only**：仅升级主固件（UEFI + OpenSBI），速度更快，风险更低

**BIOS Settings（配置处理）：**

- **Keep Current Settings**：保留当前 BIOS 设置（启动顺序、性能配置等）
- **Reset to Defaults**：恢复出厂默认设置

### 3.4. 第四步：选择升级包文件并确认

选择完策略后，直接点击 `Select Capsule File and Update`，系统弹出文件浏览器：

```
/------------------------------------------------------------------------------\
|                                File Explorer                                 |
\------------------------------------------------------------------------------/

 > ***NEW FILE***
 > ***NEW FOLDER***

 > <.>
 > <..>
   flash_tee_v0.1.Cap
   flash_v0.1.Cap




/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

选中 `.cap` 文件后，系统弹出确认对话框，显示当前选择的升级策略：

```
/-------------------------------------------------\
|  Are you sure you want to update the firmware?  |
|Update: Full System | Settings: Reset to Defaults|
\-------------------------------------------------/
```

按 `Enter` 确认开始升级，按 `ESC` 取消。

### 3.5. 第五步：等待升级完成

升级开始后，屏幕显示进度条：

```
/--------------------------------------------------\
|         Firmware update is in progress,          |
|   please DO NOT shut down or reset the system    |
|--------------------------------------------------|
|    36% [************++++++++++++++++++++++++]    |
\--------------------------------------------------/
```

> **重要：升级过程中请勿断电、关机或重启，否则可能导致固件损坏。**

### 3.6. 第六步：升级完成自动重启

升级成功后，系统显示倒计时提示并自动重启：

```
/-----------------------------------------------------\
|       Firmware update completed successfully.       |
|System will reboot in 10 seconds. Press ESC to cancel.|
\-----------------------------------------------------/
```

- 等待倒计时结束，系统自动重启加载新固件
- 按 `ESC` 可取消自动重启，手动重启

---

## 4. 升级策略组合说明

v2.0 通过两个选项的组合，实现 4 种升级策略：

| Update Scope | BIOS Settings | 效果 |
|-------------|---------------|------|
| Full System | Keep Current Settings | 升级全部组件，保留用户配置 |
| Full System | Reset to Defaults | 升级全部组件，恢复出厂设置 |
| BIOS Only | Keep Current Settings | 仅升级主固件，保留用户配置 |
| BIOS Only | Reset to Defaults | 仅升级主固件，恢复出厂设置 |

### 4.1. 各组合覆盖的分区

| 固件组件 | Full+Keep | Full+Reset | BIOS+Keep | BIOS+Reset |
|---------|:---------:|:----------:|:---------:|:----------:|
| 引导程序 (FSBL) | Update | Update | Skip | Skip |
| DDR 训练固件 (x4) | Update | Update | Skip | Skip |
| 主固件 (UEFI + OpenSBI) | Update | Update | Update | Update |
| SPL 环境变量 | Skip | Reset | Skip | Reset |
| UEFI 变量存储 | Skip | Reset | Skip | Reset |

### 4.2. 使用场景指南

**日常版本更新** ： Full System + Keep Current Settings
- 最常用的升级方式，升级全部固件组件的同时保留你的 BIOS 设置。

**修复启动异常或配置错乱** ： Full System + Reset to Defaults
- 当系统出现无法正常启动、BIOS 设置异常等问题时使用，相当于"恢复出厂 + 升级固件"。

**仅更新 UEFI/OpenSBI（引导程序无变化时）** ： BIOS Only + Keep Current Settings
- 当发布说明中明确指出"仅主固件更新"时使用，升级速度更快，风险更小。

**BIOS 设置格式变更** ： BIOS Only + Reset to Defaults 或 Full System + Reset to Defaults
- 当发布说明中提示"变量格式不兼容，需清除配置"时使用。

### 4.3. 如何选择

```
是否需要升级引导程序/ DDR 训练固件？
  ├── 是 → Update Scope 选择 "Full System"
  └── 否 → Update Scope 选择 "BIOS Only"

是否需要保留当前 BIOS 设置？
  ├── 是 → BIOS Settings 选择 "Keep Current Settings"
  └── 否 → BIOS Settings 选择 "Reset to Defaults"
```

---

## 5. 注意事项

- 升级包必须来自官方渠道，使用非官方或不匹配的升级包将被系统拒绝（PKCS#7 签名验证）。
- 选择 `Reset to Defaults` 后，所有 BIOS 自定义设置（包括启动顺序）将被清除。
- 升级过程中断电会导致固件损坏，需联系技术支持进行恢复。
- 选择策略后**无需按 `F10` 保存**，直接点击 `Select Capsule File and Update` 即可，系统会自动保存选择。

---

## 6. 常见问题

**Q：选择文件后提示升级失败怎么办？**  
请确认升级包文件是否适用于当前平台型号，并从官方渠道重新下载。

**Q：升级后 BIOS 设置全部丢失？**  
检查升级时是否选择了 "Reset to Defaults"。如果是，请重新进入 BIOS Setup 配置所需选项。

**Q：进度条停在某个百分比不动了？**  
请耐心等待，部分分区写入速度较慢，属于正常现象。若超过 30 分钟无变化，请联系技术支持。

**Q：v1.0 的 4 个 .cap 文件还能用吗？**  
v2.0 固件兼容旧的 .cap 文件，但建议使用新的统一升级包。旧文件的升级策略由文件内嵌的配置决定，不受 UI 选项影响。

**Q：选择策略后需要按 F10 保存吗？**  
不需要。直接点击 "Select Capsule File and Update" 即可，系统会在开始升级前自动保存你的选择。



