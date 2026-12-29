---
title: BMC Web 管理界面用户指南
sidebar_position: 3
---

# BMC Web 管理界面用户指南

## 1. 快速开始

### 1.1. 打开浏览器访问 BMC

1. **打开您常用的浏览器**（推荐使用Chrome、Firefox或Edge）

2. **在地址栏输入 BMC 的 IP 地址**
   ```
   https://192.168.1.100
   ```
   提示：请将上面的 IP 地址替换为您实际的 BMC IP 地址

3. **遇到安全提示？**
   
   首次访问时，浏览器可能显示"您的连接不是私密连接"或类似警告。这是正常的，因为 BMC 使用自签名证书。
   
   - **Chrome浏览器**：点击"高级" → "继续前往..."
   - **Firefox浏览器**：点击"高级" → "接受风险并继续"
   - **Edge浏览器**：点击"高级" → "继续访问..."

### 1.2. 登录界面

#### 1.2.1. 您将看到的登录页面

```
Login
+----------------------------------+
| Language: [English v]            |
| Username: [______________]       |
| Password: [______________]       |
|                                  |
|           [ Log in ]             |
+----------------------------------+
```

登录页面简洁明了，包含：

- **系统标识**：显示 BMC 系统名称或 Logo（顶部显示"Built on OpenBMC"）
- **语言选择（Language）**（部分系统支持）：可选择界面语言
- **用户名输入框（Username）**：输入您的用户名
- **密码输入框（Password）**：输入您的密码
- **登录按钮（Log in）**：点击进入系统

#### 1.2.2. 如何登录

1. **输入用户名**
   - 默认管理员用户名通常是：`root` 或 `admin`
   - 如果您有自己的账号，请使用您的用户名

2. **输入密码**
   - 首次使用？默认密码可能是：`0penBmc` 或 `admin`
   - **重要**：首次登录后请立即修改密码！

3. **点击"Log in"按钮**

4. **登录成功！** 您将进入主控制面板

#### 1.2.3. 登录遇到问题

**提示"Invalid username or password"或类似错误**

- 检查用户名和密码是否正确（注意大小写）
- 确认没有开启大写锁定键
- 尝试使用默认凭据

**多次尝试后账号被锁定**

- 等待5-30分钟后自动解锁
- 或联系管理员帮助解锁

## 2. 主页面概述

登录成功后，您将看到 BMC Web 主页面。主页面用于集中展示服务器当前状态，并提供进入各功能模块的导航入口。

```
+-------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X          Health  Power  Refresh  User menu v                  |
+-------------------------------------------------------------------------------------------------+
| Overview               | Overview                                                               |
| Logs                v  | BMC date and time                                                      |
| Hardware status     v  | ---------------------------------------------------------------------- |
| Operations          v  | System information                                                     |
| Settings            v  | Server information | Firmware information                              |
| Security and access v  | Network information | Power information                                |
| Resource management v  | ---------------------------------------------------------------------- |
|                        | Status information                                                     |
|                        | Event logs | Inventory and LEDs                                        |
+-------------------------------------------------------------------------------------------------+
```

### 2.1. 顶部导航栏

位于页面最顶部，包含：

- **系统标识**：左上角显示"Built on OpenBMC"和系统信息（如型号：$05151551，序列号：$B80001X）
- **通知图标**：显示系统告警和通知（有新消息时会高亮）
- **用户菜单**：点击右上角的用户名，可以：
  - 查看个人信息
  - 修改密码
  - 退出登录

### 2.2. 导航菜单区域

页面左侧为导航菜单区域，用于进入不同功能模块。本节只介绍导航区域的整体作用，各菜单的详细功能将在第3章按菜单顺序展开说明。

导航菜单包含以下一级菜单：

- **Overview**：查看服务器整体状态和关键摘要信息
- **Logs**：查看事件日志和 POST 代码日志（可展开）
- **Hardware status**：查看硬件清单、LED 状态和传感器（可展开）
- **Operations**：执行 KVM、固件更新、SOL 控制台、电源操作、BMC 重启和虚拟媒体操作（可展开）
- **Settings**：配置日期时间、网络参数等基础设置（可展开）
- **Security and access**：管理登录会话、用户账号、安全策略和证书（可展开）
- **Resource management**：查看功率信息并配置功率限制（可展开）

### 2.3. 用户菜单：修改密码

**保护您的账号安全，定期修改密码：**

1. 点击右上角的**用户名**
2. 选择"**Profile**"或"**Change password**"
3. 在弹出的对话框中：
   - 输入**Current password**
   - 输入**New password**（建议使用强密码）
   - 再次输入**Confirm new password**确认
4. 点击"**Save**"或"**OK**"
5. 密码修改成功！下次登录请使用新密码

**强密码建议**：

- 至少8个字符
- 包含大写字母、小写字母
- 包含数字
- 包含特殊字符（如!@#$%）
- 不要使用容易猜到的密码（如生日、123456等）


## 3. 导航菜单功能说明

本章以左侧导航菜单为主线，按一级菜单和子菜单顺序介绍各页面的功能、页面内容和常用操作。

说明：菜单名称以源码中的英文界面标签为准；中文仅作为说明辅助。

### 3.1. 概览

Overview 是登录后的默认概览页面，用于快速确认服务器整体状态。该菜单没有下级子菜单，页面会直接展示系统当前的关键信息。

```
+-------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X          Health  Power  Refresh  User menu v                  |
+-------------------------------------------------------------------------------------------------+
| Overview               | Overview                                                               |
| Logs                v  | BMC date and time                                                      |
| Hardware status     v  | ---------------------------------------------------------------------- |
| Operations          v  | System information                                                     |
| Settings            v  | Server information  | Firmware information                             |
| Security and access v  | Network information | Power information                                |
| Resource management v  | ---------------------------------------------------------------------- |
|                        | Status information                                                     |
|                        | Event logs | Inventory and LEDs                                        |
+-------------------------------------------------------------------------------------------------+
```

页面顶部：

- **BMC 日期和时间**：显示当前系统时间（如：2026-05-15 11:49:31 UTC）
- **SOL 控制台按钮**：右上角的深色按钮，点击可快速打开串口控制台

System information（系统信息）区域包含四个卡片：

- **Server information（服务器信息）**：查看型号、序列号和制造商
- **Firmware information（固件信息）**：查看运行版本、备份版本和固件版本
- **Network information（网络信息）**：查看主机名、链路状态、IPv4 和 DHCPv4
- **Power information（电源信息）**：查看功耗和功率上限

这些卡片右上角通常都有 **View more**，点击后会跳转到对应的详情页面。

Status information（状态信息）区域包含两个卡片：

- **Event logs（事件日志）**：查看严重和警告事件，并可点击 **View more** 进入完整日志页面
- **Inventory and LEDs（硬件清单和LED）**：查看硬件信息、LED 状态，并可点击 **View more** 进入完整硬件清单页面

### 3.2. 日志

Logs 菜单用于查看系统运行过程中的日志信息。展开 Logs 后可以看到两个子项：

- **Event logs**：查看 BMC 和服务器运行过程中的事件记录
- **POST code logs**：查看主机启动自检阶段的 POST 代码

#### 3.2.1. 事件日志（Event logs）

进入"日志（Logs）" → "事件日志（Event logs）"：

```
+-------------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X        Health  Power  Refresh  User menu v                                            |
+-------------------------------------------------------------------------------------------------------------------------+
| Overview                      | Event logs                                                                              |
| Logs                     ^    |                                                                                         |
|   Event logs                  | Search logs                               From date           To date                   |
|   POST code logs              | [ Search logs..................... ]   0 items   [YYYY-MM-DD]   [YYYY-MM-DD]            |
| Hardware status          v    |                                                                                         |
| Operations               v    | Filter   Delete all   Export all                                                        |
| Settings                 v    | -----------------------------------------------------------------------------------     |
| Security and access      v    | [ ]   ID   Severity   Date             Description            Status     Actions        |
| Resource management      v    | No items available                                                                      |
|                               | [20 v] Items per page                                          <   1   >                |
+-------------------------------------------------------------------------------------------------------------------------+
```

页面主要用于按时间、严重级别和状态查看日志，并支持搜索、筛选、批量导出和清除。

日志内容通常反映系统运行中的关键事件，例如电源操作、硬件异常、登录活动和配置变更。管理员可以根据需要对单条日志进行处理，也可以对多条记录统一操作。

#### 3.2.2. POST代码日志（POST code logs）

进入"日志（Logs）" → "POST代码日志（POST code logs）"：

```
+-------------------------------+-----------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X             		 Health  Power  Refresh  User menu v    |
+-------------------------------+-----------------------------------------------------------------------+
| Overview                      | POST code logs                                                        |
| Logs                      ^   |                                                                       |
|   Event logs                  | Search logs                               From date           To date |
|   POST code logs              | [ Search logs...............]   0 items   [YYYY-MM-DD]   [YYYY-MM-DD] |
| Hardware status           v   |                                                                       |
| Operations                v   |                                           Delete all   Export all     |
| Settings                  v   | --------------------------------------------------------------------- |
| Security and access       v   | [ ]  Created      Timestamp offset      Boot count      POST code     |
| Resource management       v   | No items available                                                    |
|                               | --------------------------------------------------------------------- |
|                               | [20 v] Items per page                                       <   1   > |
+-------------------------------+-----------------------------------------------------------------------+
```

POST code logs 用于查看服务器启动阶段的自检记录，适合在主机无法正常启动、卡在启动流程或需要回溯启动过程时使用。

页面支持按时间筛选和导出记录，便于将启动过程中的关键 POST 信息保存给研发或技术支持进一步分析。

### 3.3. 硬件状态

Hardware status 菜单用于查看服务器硬件运行状态和硬件清单。展开 Hardware status 后可以看到两个子项：

- **Inventory and LEDs**：查看硬件清单并管理系统识别 LED。选中这个以后，服务器的蓝灯会亮起，以便运维能找到对应的机器
- **Sensors**：查看温度、风扇、电压、功率等传感器实时数据

#### 3.3.1. 硬件清单和 LED（Inventory and LEDs）

进入"硬件状态（Hardware status）" → "硬件清单和 LED（Inventory and LEDs）"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Inventory and LEDs                                                                 |
| Logs                      v   |                                                                                    |
| Hardware status           ^   | LED light control                                                                  |
|   Inventory and LEDs          |   Power status       | System identify LED                                         |
|   Sensors                     | -----------------------------------------------------------------------------------|
| Hardware status           v   | Quick links to hardware components                                                 |
| Operations                v   | ↧ System                | ↧ DIMM slot             |   ↧ PcieSlots                  |
| Settings                  v   | ↧ BMC manager           | ↧ Power supplies        |                                |
| Security and access       v   | ↧ Chassis               | ↧ Processors            |                                |
| Resource management       v   | -----------------------------------------------------------------------------------|
|                               | System                                                                             |
|                               |   ID | Hardware type | Health | Location number | Identify LED                     |
|                               | -----------------------------------------------------------------------------------|
|                               | BMC manager / Chassis / DIMM slot / Power supplies / Processors                    |
|                               |   ID | Health | State | Location number | Identify LED                             |
|                               | -----------------------------------------------------------------------------------|
|                               | PcieSlots                                                                          |
|                               |   ID | HotPluggable | Lanes | PCIe Type                                            |
+--------------------------------------------------------------------------------------------------------------------+
```

页面由以下区域组成：

- **LED light control**：显示 **Power status**，并提供 **System identify LED** 开关，用于点亮或关闭系统识别灯，便于现场定位设备。
- **Quick links to hardware components**：提供硬件组件快速跳转入口，按三列展示：**System**、**BMC manager**、**Chassis**、**DIMM slot**、**Power supplies**、**Processors**、**Fans** 和 **Assemblies**
- **硬件组件表格**：每个组件区域下面都有列表表格。**System** 表格包含 **ID**、**Hardware type**、**Health**、**Location number**、**Identify LED**；**BMC manager**、**Chassis**、**DIMM slot**、**Power supplies**、**Processors** 主要包含 **ID**、**Health**、**State**、**Location number**、**Identify LED**；**Fans** 包含 **Name**、**Health**、**State**、**Part number**、**Serial number**；**Assemblies** 包含 **ID**、**Part number**、**Location number**、**Identify LED**。展开组件后可查看更详细字段，例如 **Name**、**Part number**、**Serial number**、**Model**、**Manufacturer**、**Power**、**Firmware version** 等

常用操作：

1. 查看 **Power status**，确认系统电源状态。
2. 打开或关闭 **System identify LED**，用于现场识别服务器。
3. 点击 **Quick links to hardware components** 中的组件名称，快速跳转到对应硬件表格。
4. 在对应组件表格中查看健康状态、序列号、型号、部件号等信息。

#### 3.3.2. 传感器（Sensors）

进入"硬件状态（Hardware status）" → "传感器（Sensors）"：

```
+-------------------------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                                             Health  Power  Refresh  User menu v   |
+-------------------------------------------------------------------------------------------------------------------------------------+
| Overview                      | Sensors                                                                                             |
| Logs                      v   |                                                                                                     |
| Hardware status           ^   | Search for sensors                                           Status filter                          |
|   Inventory and LEDs          | [ Search for sensors............... ]       0 items                                     Filter      |
|   Sensors                     | ----------------------------------------------------------------------------------------------------|
| Operations                v   | Export selected rows                                                                                |
| Settings                  v   | ----------------------------------------------------------------------------------------------------|
| Security and access       v   | [ ] Name | Status | Lower critical | Lower warning | Current value | Upper warning | Upper critical |
| Resource management       v   | No items available                                                                                  |
+-------------------------------------------------------------------------------------------------------------------------------------+
```

页面由以下区域组成：

- **Search for sensors**：按传感器名称搜索，快速定位指定传感器。
- **Status filter**：按状态筛选传感器，支持 **OK**、**Warning**、**Critical**。
- **Export selected rows**：勾选表格中的传感器后，导出选中的传感器数据。

传感器列表表格包含以下列：

- **Name**：传感器名称。
- **Status**：当前状态，常见状态包括 **OK**、**Warning**、**Critical**。
- **Lower critical**：严重低阈值。
- **Lower warning**：警告低阈值。
- **Current value**：当前实时读数，页面会随读数显示对应单位。
- **Upper warning**：警告高阈值。
- **Upper critical**：严重高阈值。

常见传感器类型：

- **温度传感器**：查看CPU、主板、内存等温度。
- **风扇传感器**：查看风扇转速，通常以 RPM 显示。
- **电压传感器**：查看12V、5V、3.3V等电源电压。
- **功率传感器**：查看系统或组件功耗。

提示：

- 可以点击支持排序的列标题调整显示顺序。
- 建议重点关注 **Warning** 和 **Critical** 状态的传感器。
- 如果传感器读数超出阈值，需要结合日志和硬件状态进一步确认原因。

### 3.4. 操作

Operations 菜单用于执行与服务器运维相关的操作。展开 Operations 后可以看到以下子项：

- **Factory reset**：恢复服务器或 BMC 相关设置
- **KVM**：通过图形控制台远程访问服务器
- **Key clear**：清除系统敏感密钥数据
- **Firmware**：查看并更新 BMC 或主机固件
- **Reboot BMC**：重启 BMC 管理控制器
- **SOL console**：通过 Serial over LAN 访问主机串口控制台
- **Server power operations**：执行服务器开机、关机和重启操作
- **Virtual media**：挂载ISO镜像或虚拟介质

#### 3.4.1. 恢复出厂设置（Factory reset）

进入"操作（Operations）" → "Factory reset"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Factory reset                                                                      |
| Logs                      v   | These functions do not perform a secure delete of any sensitive data.              |
| Hardware status           v   |                                                                                    |
| Operations                ^   | Reset options                                                                      |
|   Factory reset               | ( ) Reset server settings only                                                     |
|   KVM                         |     Platform keystore / partition NVRAM / partition configurations                 |
|   Key clear                   |                                                                                    |
|   Firmware                    | ( ) Reset BMC and server settings                                                  |
|   Reboot BMC                  |     BMC accounts / passwords / policies / LDAP / network / time of day             |
|   SOL console                 |                                                                                    |
|   Server power operations     | [ Reset ]                                                                          |
|   Virtual media               |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

Factory reset 用于恢复服务器固件设置，或同时恢复 BMC 和服务器设置。页面提示这些功能不会对敏感数据执行安全擦除。

可选操作：

- **Reset server settings only**：仅恢复服务器相关设置，包括 **Platform keystore**、**partition NVRAM** 和 **partition configurations**。
- **Reset BMC and server settings**：同时恢复 BMC 和服务器设置，包括 BMC 账号数据、已修改密码、策略、LDAP 配置、网络地址和时间设置等。

执行前会弹出确认窗口。未关闭系统时执行重置可能导致不可恢复错误，操作前需要确认当前业务状态。

#### 3.4.2.图形控制台（KVM）

进入"操作（Operations）" → "KVM"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | KVM                                                                                |
| Logs                      v   |                                                                                    |
| Hardware status           v   | Status: []                             Send Ctrl+Alt+Delete      Open in new tab   |
| Operations                ^   |                                                                                    |
|   Factory reset               | -----------------------------------------------------------------------------------|
|   KVM                         |                                                                                    |
|   Key clear                   |                              KVM console window                                    |
|   Firmware                    |                    Keyboard / video / mouse redirection                            |
|   Reboot BMC                  |                                                                                    |
|   SOL console                 |                                                                                    |
|   Server power operations     |                                                                                    |
|   Virtual media               |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

KVM 页面用于通过浏览器访问服务器图形控制台。进入页面后，系统会自动建立到 `wss://<BMC地址>/kvm/0` 的 KVM 连接，不需要单独点击启动按钮。

页面由以下区域组成：

- **Status**：显示 KVM 连接状态，包括 **Connecting**、**Connected**、**Disconnected**。
- **Send Ctrl+Alt+Delete**：连接成功后显示，用于向远程主机发送 `Ctrl+Alt+Delete` 组合键。
- **Open in new tab**：在新窗口中打开KVM控制台，便于独立查看和操作。
- **KVM console window**：显示服务器图形输出，并支持键盘、鼠标和显示重定向。

常用操作：

1. 进入 **KVM** 页面后等待状态从 **Connecting** 变为 **Connected**。
2. 在控制台窗口中操作键盘、鼠标和显示输出。
3. 需要独立窗口时点击 **Open in new tab**。
4. 需要发送组合键时点击 **Send Ctrl+Alt+Delete**。

#### 3.4.3. 密钥清除（Key clear）

进入"操作（Operations）" → "Key clear"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Key clear                                                                          |
| Logs                      v   | Securely clear sensitive data on the system                                        |
| Hardware status           v   |                                                                                    |
| Operations                ^   | This operation requires physical presence and system reboot                        |
|   Factory reset               | Due to sensitivity of the data that will be cleared, verification through physical |
|   KVM                         | presence is required to authorize this operation.                                  |
|   Key clear                   | -----------------------------------------------------------------------------------|
|   Firmware                    | Key clear options                                                                  |
|   Reboot BMC                  | ( ) None                                                                           |
|   SOL console                 |     Key clear not requested                                                        |
|   Server power operations     | ( ) Clear all                                                                      |
|   Virtual media               |     Clear all the sensitive data that is controlled by the platform firmware       |
| Settings                  v   | ( ) Clear hypervisor system key                                                    |
| Security and access       v   |     This indicates the hypervisor to clear the system key.                         |
| Resource management       v   |                                                                                    |
|                               | [ Clear ]                                                                          |
+--------------------------------------------------------------------------------------------------------------------+
```

Key clear 用于清除系统中的敏感密钥数据。由于该操作涉及敏感数据，页面提示需要物理在场确认，并且需要系统重启后才会授权执行。

页面由以下区域组成：

- **This operation requires physical presence and system reboot**：提示该操作需要现场确认和系统重启。
- **Key clear options**：选择需要清除的密钥范围。
- **Clear**：提交当前选择，并弹出确认窗口。

可选操作：

- **None**：不请求密钥清除，说明文字为 **Key clear not requested**。
- **Clear all**：清除由平台固件控制的所有敏感数据。
- **Clear hypervisor system key**：通知 hypervisor 清除 system key。
- **Clear all and set genesis IPL**、**Set factory default**：仅在 `service` 用户下显示。

点击 **Clear** 后会弹出确认窗口：**Warning: This operation is not reversible**。确认窗口会提示所选数据中的加密密钥会丢失，系统将无法解密依赖这些密钥的数据。

#### 3.4.4. 固件更新（Firmware）

进入"操作（Operations）" → "Firmware"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Firmware                                                                           |
| Logs                      v   |                                                                                    |
| Hardware status           v   | BMC                                                                                |
| Operations                ^   | Running image                         | Backup image                               |
|   Factory reset               | Version: --                           | Version: --                                |
|   KVM                         |                                       | Switch to running                          |
|   Key clear                   | -----------------------------------------------------------------------------------|
|   Firmware                    | BIOS                                                                               |
|   Reboot BMC                  | Running image                         | Backup image                               |
|   SOL console                 | Version: --                           | Version: --                                |
|   Server power operations     | -----------------------------------------------------------------------------------|
|   Virtual media               | Update firmware                                                                    |
| Settings                  v   | +------------------------------------------------------+                           |
| Security and access       v   | | Update configuration options                         |                           |
| Resource management       v   | | (*) Update first flash image                         |                           |
|                               | | ( ) Update second flash image                        |                           |
|                               | | ( ) Save the configuration                           |                           |
|                               | | (*) Do not save the configuration                    |                           |
|                               | |                                                      |                           |
|                               | | Image file                                           |                           |
|                               | | [ Add file ]                                         |                           |
|                               | |                                                      |                           |
|                               | | [ Start update ]                                     |                           |
|                               | +------------------------------------------------------+                           |
+--------------------------------------------------------------------------------------------------------------------+
```

Firmware 页面用于查看当前固件版本、切换备用镜像，并上传新的固件镜像进行更新。

页面由以下区域组成：

- **BMC** 或 **BMC and server**：显示 BMC 相关固件镜像。如果系统启用单文件上传，标题会显示为 **BMC and server**。
- **BIOS**：显示 BIOS 固件镜像。仅在系统不是单文件上传模式时显示。
- **Running image**：当前正在运行的固件镜像，显示 **Version**。
- **Backup image**：备用固件镜像，显示 **Version**；如果状态为 **Warning** 或 **Critical**，页面会显示状态图标。
- **Switch to running**：将备用镜像切换为运行镜像。该操作会触发BMC重启，服务器需要处于关机状态时才可执行。
- **Update firmware**：上传固件文件并开始更新。
- **Image file**：选择待上传的固件镜像文件。
- **Update first flash image**：更新第一份flash镜像。
- **Update second flash image**：更新第二份备份flash镜像。
- **Save the configuration**：更新时保留当前配置。
- **Do not save the configuration**：更新时不保留当前配置。
- **Start update**：开始固件更新。未选择文件时，页面会提示必填。

更新流程：

1. 确认服务器状态符合页面要求。如果页面提示 **Server must be powered off to update firmware**，需要先关闭服务器。
2. 在 **Image file** 中选择固件镜像文件。
3. 根据需要选择 **Update first flash image** 或 **Update second flash image**。
4. 根据需要选择 **Save the configuration** 或 **Do not save the configuration**。
5. 点击 **Start update**。
6. 在确认窗口中确认 **Update firmware**。
7. 等待页面提示 **Update started**，更新过程中不要断电或刷新页面。
8. 更新完成后，根据提示刷新页面并确认 **Running image** 和 **Backup image** 版本。

提示：

- 更新过程中 BMC 可能会重启，Web 界面会短暂不可用。
- 如果执行 **Switch to running**，确认窗口会提示需要 BMC 重启以运行 backup image。
- 当前代码中的页面上传入口是 **Image file**，没有单独的TFTP配置区域。

#### 3.4.5. 重启BMC（Reboot BMC）

进入"操作（Operations）" → "Reboot BMC"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Reboot BMC                                                                         |
| Logs                      v   |                                                                                    |
| Hardware status           v   | Last BMC reboot                                                                    |
| Operations                ^   | --                                                                                 |
|   Factory reset               |                                                                                    |
|   KVM                         | When you reboot the BMC, your web browser loses contact with the BMC for several   |
|   Key clear                   | minutes. When the BMC is back online, you may need to log in again.                |
|   Firmware                    |                                                                                    |
|   Reboot BMC                  | [ Reboot BMC ]                                                                     |
|   SOL console                 |                                                                                    |
|   Server power operations     |                                                                                    |
|   Virtual media               |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

Reboot BMC 用于重启管理控制器本身。该操作通常不会主动关闭主机操作系统，但重启期间 Web 界面、Redfish 接口、IPMI 网络访问和远程控制台会暂时中断。

页面由以下区域组成：

- **Last BMC reboot**：显示上一次 BMC 重启时间；如果没有获取到时间，页面显示 `--`。
- **Reboot BMC**：点击后弹出确认窗口。

操作步骤：

1. 确认当前没有正在进行的固件升级、虚拟媒体挂载或关键远程操作。
2. 点击 **Reboot BMC**。
3. 在确认窗口 **Confirm BMC reboot** 中确认操作。
4. 等待 BMC 重启完成。
5. 重新访问 BMC Web 界面并登录。

提示：

- 确认窗口会提示 **Are you sure you want to reboot the BMC?**。
- 提交成功后页面会提示 **Rebooting BMC.**。
- 如果提交失败，页面会提示 **Error rebooting BMC.**。

#### 3.4.6. 串口控制台（SOL console）

进入"操作（Operations）" → "SOL console"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      |Serial over LAN (SOL) console                                                       |
| Logs                      v   |     SOL console redirects the server's serial port output to this window.          |
| Hardware status           v   |                                                                                    |
| Operations                ^   |                                                                                    |
|   Factory reset               |                                                                                    |
|   KVM                         | Status: Connected / Disconnected                         Open in new tab           |
|   Key clear                   | -----------------------------------------------------------------------------------|
|   Firmware                    |                                                                                    |
|   Reboot BMC                  |                                                                                    |
|   SOL console                 |                              Serial console window                                 |
|   Server power operations     |                                                                                    |
|   Virtual media               |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

SOL console 用于通过 Web 页面访问服务器串口输出。进入页面后，系统会自动建立到 `wss://<BMC地址>/console/default` 的连接，并在终端窗口中显示串口内容。

页面由以下区域组成：

- **SOL console redirects the server's serial port output to this window.**：页面说明，表示串口输出会重定向到当前窗口。
- **Status**：显示 SOL 连接状态，包括 **Connected** 和 **Disconnected**。
- **Open in new tab**：在新窗口中打开SOL控制台。
- **Serial console window**：显示服务器串口输出，并支持键盘输入。

使用步骤：

1. 确认服务器已开机。如果服务器未开机，页面会提示 **System must be powered on to connect**。
2. 进入 **SOL console** 页面后查看 **Status**。
3. 状态为 **Connected** 时，可在串口窗口中查看启动日志或输入命令。
4. 需要独立窗口时点击 **Open in new tab**。
5. 使用完成后关闭页面或新窗口。

#### 3.4.7. 服务器电源操作（Server power operations）

进入"操作（Operations）" → "Server power operations"：

```
+---------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                             Health  Power  Refresh  User menu v   |
+---------------------------------------------------------------------------------------------------------------------+
| Overview                      | Server power operations                                                             |
| Logs                      v   |                                                                                     |
| Hardware status           v   | Current status                                                                      |
| Operations                ^   | Server status: On / Off / Diagnostic mode / Not available                           |
|   Factory reset               | Last power operation: --                                                            |
|   KVM                         | ------------------------------------------------------------------------------------|
|   Key clear                   | Boot settings                         | Operations                                  |
|   Firmware                    | +-------------------------------+     | Reboot server                               |
|   Reboot BMC                  | | Boot settings override        |     | (*) Orderly - operating system shuts down,  |
|   SOL console                 | | [ None                 v ]    |     |     then server reboots                     |
|   Server power operations     | | [ ] Enable one time boot      |     | ( ) Immediate - Server reboots without      |
|   Virtual media               | | TPM required policy           |     |     operating system shutting down;         |
| Settings                  v   | | Enable to ensure the system   |     |     may cause data corruption               |
| Security and access       v   | | only boots when the TPM is    |     | [ Reboot ]                                  |
| Resource management       v   | | functional.                   |     |                                             |
|                               | | [ ] Enabled                   |     | Shutdown server                             |
|                               | | [ Save ]                      |     | (*) Orderly - operating system shuts down,  |
|                               | +-------------------------------+     |     then server shuts down                  |
|                               |                                       | ( ) Immediate - Server shuts down without   |
|                               |                                       |     operating system shutting down;         |
|                               |                                       |     may cause data corruption               |
|                               |                                       | [ Shut down ]                               |
+---------------------------------------------------------------------------------------------------------------------+
```

Server power operations 用于查看服务器当前电源状态，并执行开机、重启、关机和一次性启动设置等操作。

页面由以下区域组成：

- **Current status**：显示 **Server status** 和 **Last power operation**。
- **Server status**：可能显示 **On**、**Off**、**Diagnostic mode** 或 **Not available**。
- **Last power operation**：显示上一次电源操作时间；如果没有获取到时间，页面显示 `--`。
- **Boot settings**：配置启动覆盖选项。只有系统提供启动源选项时才显示该区域。
- **Boot settings override**：选择下一次启动使用的启动源。
- **Enable one time boot**：启用一次性启动。启用后，下次启动使用指定设置，后续启动恢复默认设置。
- **TPM required policy**：启用后要求 TPM 可用时系统才允许启动。
- **Operations**：执行服务器电源操作。

电源操作：

- **Power on**：启动服务器。仅在服务器处于 **Off**（关机）状态时显示。
- **Orderly**：有序操作。重启时操作系统先关闭，然后服务器重启；关机时操作系统先关闭，然后服务器关机。该选项需要 OS 已经运行并能正常响应关机或重启请求时使用。
- **Immediate**：立即操作。重启或关机时不等待操作系统关闭，可能导致数据损坏。
- **Reboot**：按当前选择的 **Orderly** 或 **Immediate** 方式重启服务器。
- **Shut down**：按当前选择的 **Orderly** 或 **Immediate** 方式关闭服务器。

操作步骤：

1. 在 **Current status** 中确认当前服务器状态。
2. 如需修改启动设置，在 **Boot settings** 中选择启动源、一次性启动和 TPM 策略后点击 **Save**。
3. 如服务器处于关机状态，点击 **Power on** 开机。
4. 如服务器处于开机状态，选择重启或关机方式，然后点击 **Reboot** 或 **Shut down**。
5. 在确认窗口中确认操作。重启确认标题为 **Server reboot will cause outage**，关机确认标题为 **Server shutdown will cause outage**。

提示：

- 如果页面提示 **Pending one time boot**，表示下一次启动会使用一次性启动设置。
- 如果有电源操作正在进行，页面会提示当前没有可显示的操作，等待操作完成后会重新显示电源操作。
- 只读权限用户无法执行保存或电源操作。

#### 3.4.8. 虚拟媒体（Virtual media）

进入"操作（Operations）" → "Virtual media"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Virtual media                                                                      |
| Logs                      v   |                                                                                    |
| Hardware status           v   | Load image from web browser                                                        |
| Operations                ^   |                                                                                    |
|   Factory reset               | Virtual media device                                                               |
|   KVM                         | [ Add file ]                                                                       |
|   Key clear                   |                                                                                    |
|   Firmware                    |                                                                                    |
|   Reboot BMC                  | [ Start ]                                                                          |
|   SOL console                 |                                                                                    |
|   Server power operations     |                                                                                    |
|   Virtual media               |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

Virtual media 用于将本地浏览器中的镜像文件挂载到主机侧，常用于安装操作系统、系统恢复或运行诊断工具。

页面由以下区域组成：

- **Load image from web browser**：从当前浏览器选择本地镜像文件并挂载。
- **Virtual media device**：虚拟媒体设备名称。
- **Add file**：选择本地镜像文件。
- **Start**：启动虚拟媒体挂载。未选择文件前，该按钮为灰色不可用状态。
- **Stop**：镜像挂载后显示，用于停止当前虚拟媒体挂载。

使用步骤：

1. 在 **Load image from web browser** 区域点击 **Add file**。
2. 选择需要挂载的本地镜像文件。
3. 文件选择完成后，点击 **Start** 开始挂载。
4. 挂载成功后，主机侧会识别到虚拟媒体设备。
5. 使用完成后点击 **Stop** 停止挂载。

提示：

- 未选择镜像文件时，**Start** 按钮不可点击。
- 如果本地镜像读取失败，页面会提示 **Error reading file. Closing server.**。
- 停止挂载成功时，页面会提示 **Server closed successfully**。

### 3.5. 设置

Settings 菜单用于配置 BMC 基础系统参数。展开 Settings 后可以看到以下子项：

- **Date and time**：配置 BMC 日期、时间和 NTP 服务器
- **Network**：配置 BMC 网络接口、主机名、IP 地址、网关和 DNS
- **Power restore policy**：配置交流电恢复后的服务器上电策略
- **SNMP Alerts**：配置SNMP Trap告警目的地址

#### 3.5.1. 日期和时间（Date and time）

进入"设置（Settings）" → "Date and time"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Date and time                                                                      |
| Logs                      v   | The date and time can be updated based on the local browser timezone.              |
| Hardware status           v   |                                                                                    |
| Operations                v   | Date                              | Time                                           |
| Settings                  ^   | YYYY-MM-DD                        | HH:MM:SS                                       |
|   Date and time               | -----------------------------------------------------------------------------------|
|   Network                     | Configure settings                                                                 |
|   Power restore policy        | ( ) Manual                                                                         |
|   SNMP Alerts                 |     Date                          | 24-hour time (UTC)                             |
| Security and access       v   |     YYYY-MM-DD                    | HH:MM                                          |
| Resource management       v   |     [ 2024-02-27              ]   | [ 23:26              ]                         |
|                               |                                                                                    |
|                               | (*) NTP                                                                            |
|                               |     Server 1              | Server 2              | Server 3                       |
|                               |     [                  ]  | [                ]    | [                ]             |
|                               |                                                                                    |
|                               | [ Save settings ]                                                                  |
+--------------------------------------------------------------------------------------------------------------------+
```

Date and time 页面用于查看和配置 BMC 日期、时间以及 NTP 服务器。页面顶部会提示可以基于本地浏览器时区更新时间。

页面由以下区域组成：

- **Date**：显示当前 BMC 日期。
- **Time**：显示当前 BMC 时间。
- **Configure settings**：配置日期和时间。
- **Manual**：手动设置日期和时间，日期格式为 **YYYY-MM-DD**，时间格式为 **HH:MM**。
- **NTP**：使用 NTP 服务器同步时间。
- **Server 1 / Server 2 / Server 3**：配置 NTP 服务器地址，其中 Server 1 为必填。
- **Save settings**：保存日期和时间配置。

建议配置：

1. 网络可达时优先使用 **NTP** 自动同步。
2. 使用企业内部 NTP 服务器，或使用可靠的外部 NTP 服务器。
3. 修改时间后检查事件日志时间戳是否符合预期。

#### 3.5.2. 网络设置（Network）

进入"设置（Settings）" → "Network"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Network                                                                            |
| Logs                      v   | Configure BMC network settings                                                     |
| Hardware status           v   |                                                                                    |
| Operations                v   | Network settings                                                                   |
| Settings                  ^   | Hostname [Edit]   | Use domain name    | Use DNS servers    | Use NTP servers      |
|   Date and time               | V100              | [on] Enabled       | [on] Enabled       | [on] Enabled         |
|   Network                     | -----------------------------------------------------------------------------------|
|   Power restore policy        | Tabs:  eth0  |  eth1  |  usb0                                                      |
|   SNMP Alerts                 | -----------------------------------------------------------------------------------|
| Security and access       v   | Link status: LinkUp                    | Speed (mbps): 1000                        |
| Resource management       v   |                                                                                    |
|                               | Interface settings                                                                 |
|                               | FQDN: V100                             | MAC address: [________________]           |
|                               |                                                                                    |
|                               | IPv4                                                                               |
|                               | DHCP: [on] Enabled                                                                 |
|                               | IPv4 addresses                                       [ Add static IPv4 address ]   |
|                               | IP address       | Gateway        | Subnet mask       | Address origin             |
|                               | [__________]     | [__________]   | [__________]      | DHCP                       |
|                               |                                                                                    |
|                               | Static DNS                                           [ Add IP address ]            |
|                               | IP address                                                                         |
|                               | No items available                                                                 |
+--------------------------------------------------------------------------------------------------------------------+
```

Network 页面用于配置 BMC 网络设置，包括主机名、域名/DNS/NTP 开关、网络接口状态、IPv4 地址和静态 DNS。

页面由以下区域组成：

- **Network settings**：显示 **Hostname**，并提供编辑入口；同时显示 **Use domain name**、**Use DNS servers**、**Use NTP servers** 开关。
- **Interface tabs**：按网络接口显示页签，例如 **eth0**、**eth1**、**usb0**。
- **Link status / Speed (mbps)**：显示当前接口链路状态和速率。
- **Interface settings**：显示当前接口的 **FQDN** 和 **MAC address**。
- **IPv4**：显示 **DHCP** 开关和IPv4地址表。
- **IPv4 addresses**：显示 **IP address**、**Gateway**、**Subnet mask**、**Address origin**，并支持 **Add static IPv4 address**。
- **Static DNS**：显示静态DNS地址表，并支持 **Add IP address**。

常用操作：

1. 在 **Network settings** 中点击编辑图标修改 **Hostname**。
2. 按需开启或关闭 **Use domain name**、**Use DNS servers**、**Use NTP servers**。
3. 切换 **eth0 / eth1 / usb0** 页签查看不同接口。
4. 在 **IPv4** 区域查看DHCP地址，或点击 **Add static IPv4 address** 添加静态IPv4地址。
5. 在 **Static DNS** 区域点击 **Add IP address** 添加DNS服务器。
6. 修改 IP 地址后，需要使用新的地址重新访问 BMC。

#### 3.5.3. 电源恢复策略（Power restore policy）

进入"设置（Settings）" → "Power restore policy"：

```
+---------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                             Health  Power  Refresh  User menu v   |
+---------------------------------------------------------------------------------------------------------------------+
| Overview                      | Power restore policy                                                                |
| Logs                      v   | Configure power policy to determine how the system starts after a power disturbance.|
| Hardware status           v   |                                                                                     |
| Operations                v   | Power restore policies                                                              |
| Settings                  ^   | ( ) Always on  - The system always powers on when power is applied.                 |
|   Date and time               | ( ) Always off - The system always remains powered off when power is applied.       |
|   Network                     | ( ) Last state - The system returns to its last on or off power state.              |
|   Power restore policy        |                                                                                     |
|   SNMP Alerts                 | [ Save settings ]                                                                   |
| Security and access       v   |                                                                                     |
| Resource management       v   |                                                                                     |
+---------------------------------------------------------------------------------------------------------------------+
```

Power restore policy用于配置交流电恢复后服务器的上电策略。

可选策略包括：

- **Always on**：来电后系统始终自动开机。
- **Always off**：来电后系统保持关机。
- **Last state**：来电后恢复断电前的开机或关机状态。

点击 **Save settings** 保存配置。保存成功时页面提示 **Power restore policy updated successfully.**。

#### 3.5.4. SNMP告警（SNMP Alerts）

进入"设置（Settings）" → "SNMP Alerts"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | SNMP Alerts                                                                        |
| Logs                      v   | Set the Simple Network Management Protocol (SNMP) traps with an IP address         |
| Hardware status           v   | and port.                                                                          |
| Operations                v   |                                                             [ Add destination ]    |
| Settings                  ^   | Selected rows toolbar: Delete                                                      |
|   Date and time               | -----------------------------------------------------------------------------------|
|   Network                     | [ ]  IP address                         Port                         Actions       |
|   Power restore policy        | No items available                                                                 |
|   SNMP Alerts                 |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

SNMP Alerts 页面用于配置 SNMP Trap 告警目的地址。页面会将 BMC 告警发送到指定 IP 地址和端口。

页面由以下区域组成：

- **Add destination**：新增SNMP告警目的地址。
- **Selected rows toolbar: Delete**：选中多行后批量删除目的地址。
- **Table**：显示 **IP address**、**Port** 和行级删除操作。
- **Add SNMP alert destination**：新增目的地址弹窗，包含 **IP address** 和 **Port**。

常用操作：

1. 点击 **Add destination**。
2. 在弹窗中填写 **IP address** 和 **Port**。
3. 保存后，目的地址会显示在表格中。
4. 需要删除时，可使用行级删除按钮，或选择多行后批量删除。

### 3.6. 安全与访问

Security and access 菜单用于管理 BMC 访问控制、认证、安全策略和证书。展开 Security and access 后可以看到以下子项：

- **Sessions**：查看和断开当前登录会话
- **LDAP**：配置 LDAP 认证和角色组映射
- **User management**：管理 BMC 本地用户账号和权限
- **Policies**：配置SSH、IPMI、VirtualTPM、RTAD和Web会话超时等安全策略
- **Certificates**：管理HTTPS、LDAP等服务使用的证书

#### 3.6.1. 会话管理（Sessions）

进入"安全和访问（Security and access）" → "Sessions"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Sessions                                                                           |
| Logs                      v   |                                                                                    |
| Hardware status           v   | Search sessions                                           0 items                  |
| Operations                v   | [ Search sessions................ ]                                                |
| Settings                  v   |                                                                                    |
| Security and access       ^   | -----------------------------------------------------------------------------------|
|   Sessions                    | [ ]  Session ID      Context      Username      IP address      Actions            |
|   LDAP                        | No items available                                                                 |
|   User management             | -----------------------------------------------------------------------------------|
|   Policies                    | [20 v] Items per page                                            <   1   >         |
|   Certificates                |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

Sessions 页面用于查看当前登录会话，并在需要时断开指定会话。

页面由以下区域组成：

- **Search sessions**：按关键字搜索会话。
- **Table**：显示 **Session ID**、**Context**、**Username**、**IP address** 和操作列。
- **Items per page**：控制每页显示的会话数量。

在表格的 **Actions** 列点击 **Disconnect** 时会弹出确认窗口，提示该操作不可撤销。

#### 3.6.2. LDAP认证（LDAP）

进入"安全和访问（Security and access）" → "LDAP"：

```
+-----------------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                      Health  Power  Refresh  User menu v                  |
+-------------------------------+---------------------------------------------------------------------------------------------+
| Overview                      | LDAP                                                                                        |
| Logs                      v   | Configure LDAP settings and manage role groups                                              |
| Hardware status           v   |                                                                                             |
| Operations                v   | Settings                                                                                    |
| Settings                  v   | LDAP authentication                                                                         |
| Security and access       ^   | [ ] Enable                                                                                  |
|   Sessions                    | -----------------------------------------------------------------------------------------   |
|   LDAP                        | Secure LDAP using SSL                 | Service type                                        |
|   User management             | A CA certificate and an LDAP          | (o) OpenLDAP                                        |
|   Policies                    | certificate are required to enable    | ( ) Active Directory                                |
|   Certificates                | secure LDAP                           |                                                     |
| Resource management       v   | [ ] Enable                            | Server URI      Bind DN      Bind password          |
|                               | CA Certificate valid until            | ldap:// [____] [________]   [________]              |
|                               | --                                   |                                                      |
|                               | LDAP Certificate valid until          | Base DN        User ID attribute - optional         |
|                               | --                                   | [________]    [________]                             |
|                               | Manage SSL certificates               | Group ID attribute - optional                       |
|                               |                                      | [________]                                           |
|                               | -----------------------------------------------------------------------------------------   |
|                               | [ Save settings ]                                                                           |
|                               |                                                                                             |
|                               | Role groups                                                                                 |
|                               | [i] LDAP authentication must be enabled to modify role groups.                              |
|                               |                                                           [ Add role group ]                |
|                               | -----------------------------------------------------------------------------------------   |
|                               | [ ]      Group name                         Group privilege                                 |
|                               | No items available                                                                          |
+-------------------------------+---------------------------------------------------------------------------------------------+
```

LDAP 页面用于配置 LDAP 认证，并管理远程组到本地权限的映射关系。

页面由以下区域组成：

- **LDAP authentication**：启用或关闭 LDAP 认证。
- **Secure LDAP using SSL**：启用安全 LDAP。启用前需要 CA 证书和 LDAP 证书。
- **Manage SSL certificates**：跳转到证书页面管理LDAP相关证书。
- **Service type**：选择 **OpenLDAP** 或 **Active Directory**。
- **Server URI**：LDAP 服务器地址。启用安全 LDAP 后 URI 会使用 `ldaps`。
- **Bind DN / Bind password / Base DN**：LDAP 绑定账号和搜索基础 DN。
- **User ID attribute / Group ID attribute**：用户和组属性，可选。
- **Role groups**：配置远程组和本地权限的映射，支持新增、编辑、删除和批量删除。

#### 3.6.3. 用户管理（User management）

进入"安全和访问（Security and access）" → "User management"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | User management                                                                    |
| Logs                      v   |                                                                                    |
| Hardware status           v   |                                        [ Account policy settings ]  [ Add user ]   |
| Operations                v   |                                                                                    |
| Settings                  v   | Selected rows toolbar: Delete | Enable | Disable                                   |
| Security and access       ^   | -----------------------------------------------------------------------------------|
|   Sessions                    | [ ]  Username                 Privilege              Status              Actions   |
|   LDAP                        | root                         Administrator          Enabled             Edit/Delete|
|   User management             | -----------------------------------------------------------------------------------|
|   Policies                    | View privilege role descriptions                                                   |
|   Certificates                | Privilege | Administrator | Operator | ReadOnly | NoAccess                         |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

User management 页面用于管理本地 BMC 用户账号、账号状态和权限角色。

页面由以下区域组成：

- **Account policy settings**：配置账号策略，例如最大登录失败次数、解锁方式和超时时间。
- **Add user**：新增用户。
- **Selected rows toolbar**：选择用户后执行 **Delete**、**Enable** 或 **Disable**。
- **Table**：显示 **Username**、**Privilege**、**Status** 和操作列。
- **View privilege role descriptions**：查看权限角色说明，包括 **Privilege**、**Administrator**、**Operator**、**ReadOnly**、**NoAccess**。

新增或编辑用户时，弹窗中可配置 **Account status**、**Username**、**Privilege**、**User password** 和 **Confirm user password**。

#### 3.6.4. 策略（Policies）

进入"安全和访问（Security and access）" → "Policies"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Policies                                                                           |
| Logs                      v   |                                                                                    |
| Hardware status           v   |                                                                                    |
| Operations                v   | BMC shell (via SSH)                                      [ ] Disabled              |
| Settings                  v   | Allow access to shell sessions via SSH, through port 22 on the BMC.                |
| Security and access       ^   | -----------------------------------------------------------------------------------|
|   Sessions                    | Network IPMI (out-of-band IPMI)                          [ ] Disabled              |
|   LDAP                        | Allow remote management of the platform via IPMI.                                  |
|   User management             | -----------------------------------------------------------------------------------|
|   Policies                    | VirtualTPM                                               [ ] Disabled              |
|   Certificates                | Enabling vTPM makes a TPM available to the guest operating system.                 |
| Resource management       v   | -----------------------------------------------------------------------------------|
|                               | RTAD                                                     [ ] Disabled              |
|                               | This option enables or disables the Remote Trusted Attestation Daemon              |
|                               | for host firmware.                                                                 |
|                               | -----------------------------------------------------------------------------------|
|                               | WEB Session Timeout                                      [ 30 Minutes v ]          |
+--------------------------------------------------------------------------------------------------------------------+
```

Policies 页面用于配置 BMC 安全访问策略。

页面由以下区域组成：

- **BMC shell (via SSH)**：允许通过 BMC 的 22 端口访问 Shell 会话。
- **Network IPMI (out-of-band IPMI)**：启用或关闭网络IPMI访问。
- **VirtualTPM**：启用或关闭VirtualTPM安全设置。
- **RTAD**：启用或关闭Remote Trusted Attestation Daemon。
- **WEB Session Timeout**：配置Web会话超时时间，常见选项包括 **30 Minutes**、**1 Hour**、**2 Hours**、**4 Hours**、**8 Hours** 和 **1 Day**。

启用或关闭部分策略时，页面会弹出确认窗口。

#### 3.6.5. 证书（Certificates）

进入"安全和访问（Security and access）" → "Certificates"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Certificates                                                                       |
| Logs                      v   |                                                                                    |
| Hardware status           v   |                                  [ Generate CSR ]     [ Add new certificate ]      |
| Operations                v   |                                                                                    |
| Settings                  v   | -----------------------------------------------------------------------------------|
| Security and access       ^   | Certificate        Issued by      Issued to      Valid from    Valid until Actions |
|   Sessions                    | HTTPS Certificate  --             --             --            --          Replace |
|   LDAP                        | LDAP Certificate   --             --             --            --          Delete  |
|   User management             | CA Certificate     --             --             --            --          Delete  |
|   Policies                    |                                                                                    |
|   Certificates                |                                                                                    |
| Resource management       v   |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

Certificates 页面用于管理 BMC Web HTTPS 访问、LDAP 和 CA 证书。

页面由以下区域组成：

- **Generate CSR**：生成证书签名请求。
- **Add new certificate**：上传新证书。
- **Table**：显示 **Certificate**、**Issued by**、**Issued to**、**Valid from**、**Valid until** 和操作列。
- **Actions**：HTTPS证书通常支持 **Replace**，LDAP Certificate和CA Certificate支持 **Delete** 或重新添加。

证书过期或即将过期时，页面顶部会显示告警提示。生成CSR或上传证书时会打开弹窗，弹窗中选择证书类型并填写或上传相应内容。

### 3.7. 资源管理

Resource management 菜单用于查看和管理服务器资源。当前主要子项为：

- **Power**：查看当前功耗，并配置服务器功率上限

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Resource management                                                                |
| Logs                      v   | -----------------------------------------------------------------------------------|
| Hardware status           v   | Power                                                                              |
| Operations                v   |                                                                                    |
| Settings                  v   |                                                                                    |
| Security and access       v   |                                                                                    |
| Resource management       ^   |                                                                                    |
|   Power                       |                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

#### 3.7.1. 功率管理（Power）

进入"资源管理（Resource management）" → "Power"：

```
+--------------------------------------------------------------------------------------------------------------------+
| Built on OpenBMC | S05-15 B80001X                                            Health  Power  Refresh  User menu v   |
+--------------------------------------------------------------------------------------------------------------------+
| Overview                      | Power                                                                              |
| Logs                      v   | Set a power cap to keep power consumption at or below the specified value in watts |
| Hardware status           v   |                                                                                    |
| Operations                v   | Current power consumption                                                          |
| Settings                  v   | -- W                                                                               |
| Security and access       v   |                                                                                    |
| Resource management       ^   | Power cap setting                                                                  |
|   Power                       | [ ] Apply power cap                                                                |
|                               |                                                                                    |
|                               | Power cap value (in watts)                                                         |
|                               | Value must be between 1 and 10000                                                  |
|                               | [__________]                                                                       |
|                               |                                                                                    |
|                               | [ Save ]                                                                           |
+--------------------------------------------------------------------------------------------------------------------+
```

Power 页面用于查看服务器当前功耗，并在支持的平台上配置功率上限。该功能常用于机房功耗控制、散热规划和容量管理。

页面由以下区域组成：

- **Current power consumption**：显示当前功耗，单位为W；如果无法获取，则显示不可用状态。
- **Power cap setting**：通过 **Apply power cap** 开关启用或关闭功率上限输入。
- **Power cap value (in watts)**：设置功率上限，允许范围为 **1** 到 **10000**。
- **Save**：保存功率上限配置。

使用建议：

1. 设置功率上限前确认业务性能要求。
2. 不要把上限设置得过低，否则可能影响CPU频率和系统性能。
3. 修改后观察 **Sensors**、**Event logs** 和业务负载表现。
4. 机房批量部署时建议统一记录每台设备的功率策略。

## 4. 帮助与支持

### 4.1. 常见问题

**Q: 忘记密码怎么办？**
A: 联系管理员重置密码。如果您是唯一的管理员，可能需要通过物理方式重置 BMC。

**Q: 页面显示不正常或加载很慢？**
A: 

- 清除浏览器缓存和Cookie
- 尝试使用其他浏览器
- 检查网络连接
- 刷新页面（F5）

**Q: 无法控制服务器电源？**
A: 

- 确认您的账号有足够权限
- 检查服务器物理电源连接
- 查看事件日志了解详细错误

**Q: 传感器显示异常值？**
A: 

- 刷新页面查看最新数据
- 如果持续异常，可能是硬件问题
- 查看事件日志
- 联系技术支持

**Q: 会话超时频繁？**
A: 

- 在"设置"中增加会话超时时间
- 检查网络连接稳定性

### 4.2. 安全提示

保护您的 BMC 安全：

1. **立即修改默认密码**
   - 首次登录后第一件事

2. **使用强密码**
   - 至少8位，包含大小写字母、数字和特殊字符

3. **定期更换密码**
   - 建议每3-6个月更换一次

4. **及时退出登录**
   - 使用完毕后点击"退出"
   - 不要直接关闭浏览器

5. **不要共享账号**
   - 每个人使用自己的账号
   - 便于审计和追踪

6. **定期检查用户列表**
   - 删除不再使用的账号
   - 确认所有账号都是授权的

7. **保持固件更新**
   - 定期检查并安装安全更新

### 4.3. 获取更多帮助

联系支持：

- 查看硬件厂商提供的文档
- 联系您的系统管理员
- 访问OpenBMC社区：https://discord.gg/69Km47zH98

学习资源：

- OpenBMC官方文档：https://github.com/openbmc/docs
- 硬件厂商支持网站

## 5. 快速参考

### 5.1. 常用操作速查

| 操作 | 位置 | 说明 |
|------|------|------|
| 查看服务器状态 | Overview | 首页即可看到 |
| 开机/关机 | Server power operations | 选择操作并确认 |
| 查看温度 | Sensors | 查找温度传感器 |
| 查看日志 | Event logs | 了解历史事件 |
| 查看 POST 代码 | POST code logs | 排查启动卡住问题 |
| 修改密码 | User menu → Profile | 定期更换 |
| 添加用户 | User management | 需要管理员权限 |
| 设置时间 | Settings → Date and time | 配置NTP或手动时间 |
| 配置网络 | Settings → Network | 修改 IP 地址等 |
| 更新固件 | Firmware | 谨慎操作 |
| 重启BMC | Reboot BMC | 仅重启管理控制器 |
| 管理会话 | Sessions | 查看或终止登录会话 |
| 配置策略 | Policies | 设置安全访问规则 |
| 管理证书 | Certificates | 替换HTTPS或CA证书 |
| 管理功率 | Power | 查看功耗和功率上限 |
| 退出登录 | User menu → Log out | 使用完毕后 |

### 5.2. 状态指示说明

| 图标/颜色 | 含义 |
|-----------|------|
| 🟢 绿色 / ✅ | 正常、运行中 |
| 🟡 黄色 / ⚠️ | 警告、需要关注 |
| 🔴 红色 / ❌ | 错误、严重问题 |
| ⚪ 灰色 / ⭕ | 关闭、未运行 |
| 🔵 蓝色 / ℹ️ | 信息提示 |
