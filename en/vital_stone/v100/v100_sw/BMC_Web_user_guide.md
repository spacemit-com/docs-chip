---
title: BMC Web User Guide
sidebar_position: 3
---

# BMC Web User Guide

## 1. Getting Started

### 1.1. Accessing the BMC in a Browser

1. **Open a supported web browser.** Chrome, Firefox, and Edge are recommended.

2. **Enter the BMC IP address in the address bar:**
   ```
   https://192.168.1.100
   ```
   Note: Replace the IP address above with the actual IP address assigned to your BMC.

3. **If a security warning appears**

   On the first visit, the browser may display a warning such as “Your connection is not private.” This is expected when the BMC uses a self-signed certificate.

   - **Chrome**: Click **Advanced** >  **Proceed to...**.
   - **Firefox**: Click **Advanced** >  **Accept the Risk and Continue**.
   - **Edge**: Click **Advanced** >  **Continue to...**.

### 1.2. Logging In

#### 1.2.1. Login Page Overview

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

The login page contains:

- **System branding**: Displays the BMC system name or logo ("Built on OpenBMC" at the top).
- **Language**: Selects the interface language when language selection is supported.
- **Username**: Enter your account username.
- **Password**: Enter your account password.
- **Log in**: Signs in to the BMC Web interface.

#### 1.2.2. Signing In

1. **Enter your username.**
   - The default administrator username is typically `root` or `admin`.
   - Use your assigned account if one has been created for you.

2. **Enter your password.**
   - For a first-time login, the default password may be `0penBmc` or `admin`.
   - **Important**: Change the default password immediately after your first login.

3. **Click Log in.**

4. **You're in.** The main dashboard loads automatically.

#### 1.2.3. Login Troubleshooting

 **Displays "Invalid username or password" or similar error**

- Verify the user name and password, including letter case.
- Confirm that Caps Lock is not enabled.
- Try the applicable default credentials.

**Account locked after repeated failed attempts**

- Wait 5 to 30 minutes for the account to unlock automatically.
- Alternatively, contact your administrator to have the account unlocked.

## 2. Main Page Overview

After signing in, the BMC Web main page displays the current server status and provides navigation to the available functional areas.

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

### 2.1. Top Navigation Bar

Located at the very top of the page, the top navigation bar includes:

- **System identification**: The upper-left corner shows "Built on OpenBMC" together with system details (for example, model `$05151551` and serial number `$B80001X`).
- **Notifications**: Displays system alerts and notifications, and highlights when new messages arrive.
- **User menu**: Click your username in the upper-right corner to:
  - View your profile information.
  - Change your password.
  - Log out.

### 2.2. Navigation Menu

The navigation menu on the left provides access to the functional areas described in Chapter 3. This section provides an overview of the navigation menu. Chapter 3 describes each menu item and its features in the order they appear.

- **Overview**: View the server's overall status and key summary information.
- **Logs**: View event logs and POST code logs. This menu can be expanded.
- **Hardware status**: View hardware inventory, LED states, and sensors. This menu can be expanded.
- **Operations**: Perform KVM, firmware update, SOL console, power, BMC reboot, and virtual media operations. This menu can be expanded.
- **Settings**: Configure date/time, network parameters, and other base settings. This menu can be expanded.
- **Security and access**: Manage login sessions, user accounts, security policies, and certificates. This menu can be expanded.
- **Resource management**: View power information and configure power limits. This menu can be expanded.

### 2.3. Changing the Password from the User Menu

**Change the password regularly to protect the account:**

1. Click your **username** in the upper-right corner.
2. Select **Profile** or **Change password**.
3. In the dialog box:
   - Enter your **Current password**.
   - Enter a **New password** (We recommend using a strong password.).
   - Re-enter the new password to **Confirm new password**.
4. Click **Save** or **OK**.
5. Your password is updated. Use the new password the next time you log in.

**Strong password recommendations:**

- At least 8 characters.
- A mix of uppercase and lowercase letters.
- At least one number.
- At least one special character (e.g., `!@#$%`).
- Avoid easily guessed values, such as birthdays or `123456`.

## 3. Navigation Menu Reference

This chapter follows the left-hand navigation structure, describing the purpose, layout, and common tasks for each page in top-level menu order.

Note: Menu names reflect the English UI labels used in the source code; any localized labels are provided only as a reference.

### 3.1. Overview

**Overview** is the default landing page after login, giving you an at-a-glance summary of overall server status. This menu has no sub-items; the page displays the system's key information directly.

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

At the top of the page:

- **BMC date and time**: Shows the current system time (for example, `2026-05-15 11:49:31 UTC`).
- **SOL console button**: The dark button in the upper-right corner opens the serial console directly.

The **System information** section presents four cards:

- **Server information**: Model, serial number, and manufacturer.
- **Firmware information**: Running version, backup version, and firmware version.
- **Network information**: Hostname, link status, IPv4 address, and DHCPv4 status.
- **Power information**: Power consumption and power cap.

Most of these cards have a **View more** link in its upper-right corner that navigates to the corresponding detail page.

The **Status information** section presents two cards:

- **Event logs**: Displays critical and warning events; click **View more** to open the full log page.
- **Inventory and LEDs**: Displays hardware inventory and LED status; click **View more** to open the full hardware inventory page.

### 3.2. Logs

The **Logs** menu provides access to system runtime log data. Expanding **Logs** reveals two sub-items:

- **Event logs**: Records of BMC and server runtime events.
- **POST code logs**: POST codes captured during the host's boot self-test phase.

#### 3.2.1. Event Logs

Navigate to **Logs → Event logs**:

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

This page lets you review logs by time range, severity, and status, with support for searching, filtering, bulk export, and clearing.

Log entries typically capture key runtime events, including power operations, hardware faults, login activity, and configuration changes. Administrators can act on individual entries or apply operations to multiple records at once.

#### 3.2.2. POST Code Logs

Navigate to **Logs → POST code logs**:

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

**POST code logs** capture the server's boot-time self-test records — useful when a host fails to boot, stalls during boot, or when you need to trace the boot sequence retroactively.

The page supports filtering and exporting by time range, making it easy to hand off key POST data to engineering or technical support for further analysis.

### 3.3. Hardware Status

The **Hardware status** menu provides visibility into server hardware health and inventory. Expanding **Hardware status** reveals two sub-items:

- **Inventory and LEDs**: View hardware inventory and control the system identification LED. Selecting this option lights the server's blue identify LED so operations staff can locate the physical machine.
- **Sensors**: View real-time temperature, fan, voltage, and power sensor data.

#### 3.3.1. Inventory and LEDs

Navigate to **Hardware status → Inventory and LEDs**:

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

The page consists of the following areas:

- **LED light control**: Displays **Power status** and provides a **System identify LED** toggle for lighting or extinguishing the identification LED, aiding physical device location.
- **Quick links to hardware components**: A three-column set of jump links to hardware component sections — **System**, **BMC manager**, **Chassis**, **DIMM slot**, **Power supplies**, **Processors**, **Fans**, and **Assemblies**.
- **Hardware component tables**: Each component section includes a corresponding table below it. The **System** table includes **ID**, **Hardware type**, **Health**, **Location number**, and **Identify LED**. The **BMC manager**, **Chassis**, **DIMM slot**, **Power supplies**, and **Processors** tables primarily include **ID**, **Health**, **State**, **Location number**, and **Identify LED**. The **Fans** table includes **Name**, **Health**, **State**, **Part number**, and **Serial number**. The **Assemblies** table includes **ID**, **Part number**, **Location number**, and **Identify LED**. Expanding a component reveals additional fields, such as **Name**, **Part number**, **Serial number**, **Model**, **Manufacturer**, **Power**, and **Firmware version**.

Common tasks:

1. Check **Power status** to confirm the system's power state.
2. Toggle **System identify LED** on or off to locate the server on-site.
3. Click a component name under **Quick links to hardware components** to jump directly to its table.
4. Review health status, serial numbers, model, and part numbers in the relevant component table.

#### 3.3.2. Sensors

Navigate to **Hardware status → Sensors**:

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

The page consists of the following areas:

- **Search for sensors**: Search by sensor name to quickly locate a specific sensor.
- **Status filter**: Filter sensors by status — **OK**, **Warning**, or **Critical**.
- **Export selected rows**: Select rows in the table to export the corresponding sensor data.

The sensor table includes the following columns:

- **Name**: The sensor's name.
- **Status**: Current status — typically **OK**, **Warning**, or **Critical**.
- **Lower critical**: The lower critical threshold.
- **Lower warning**: The lower warning threshold.
- **Current value**: The live reading, shown with its unit.
- **Upper warning**: The upper warning threshold.
- **Upper critical**: The upper critical threshold.

Common sensor categories:

- **Temperature sensors**: Monitor CPU, motherboard, and memory temperatures.
- **Fan sensors**: Monitor fan speed, typically reported in RPM.
- **Voltage sensors**: Monitor supply rails such as 12V, 5V, and 3.3V.
- **Power sensors**: Monitor system- or component-level power consumption.

Tips:

- Click a sortable column header to reorder the table.
- Pay particular attention to sensors in **Warning** or **Critical** status.
- If a reading exceeds its threshold, cross-reference the event logs and hardware status to confirm the root cause.

### 3.4. Operations

The **Operations** menu groups tasks related to server maintenance and control. Expanding **Operations** reveals the following sub-items:

- **Factory reset**: Restore server or BMC settings.
- **KVM**: Access the server's graphical console remotely.
- **Key clear**: Erase sensitive key material from the system.
- **Firmware**: View and update BMC or host firmware.
- **Reboot BMC**: Restart the baseboard management controller.
- **SOL console**: Access the host's serial console via Serial over LAN.
- **Server power operations**: Power the server on, off, or restart it.
- **Virtual media**: Mount an ISO image or other virtual media.

#### 3.4.1. Factory Reset

Navigate to **Operations → Factory reset**:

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

**Factory reset** restores server firmware settings, or the BMC and server settings together. The page notes that these functions do not perform a secure erase of sensitive data.

Available options:

- **Reset server settings only**: Restores server-related settings only, including the **Platform keystore**, **partition NVRAM**, and **partition configurations**.
- **Reset BMC and server settings**: Restores both BMC and server settings, including BMC account data, modified passwords, policies, LDAP configuration, network addresses, and time settings.

A confirmation dialog appears before the reset executes. Running a reset while the system is still powered on can lead to unrecoverable errors, so confirm the current workload state before proceeding.

#### 3.4.2. KVM

Navigate to **Operations → KVM**:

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

The **KVM** page provides browser-based access to the server's graphical console. On page load, the system automatically establishes a KVM connection to `wss://<BMC address>/kvm/0` — no separate launch action is required.

The page consists of the following areas:

- **Status**: Shows the KVM connection state — **Connecting**, **Connected**, or **Disconnected**.
- **Send Ctrl+Alt+Delete**: Appears once connected; sends a `Ctrl+Alt+Delete` key combination to the remote host.
- **Open in new tab**: Opens the KVM console in a separate window for independent viewing and control.
- **KVM console window**: Displays the server's graphical output and supports keyboard, mouse, and video redirection.

Common tasks:

1. Open the **KVM** page and wait for **Status** to change from **Connecting** to **Connected**.
2. Interact with the console window using keyboard, mouse, and video output.
3. Click **Open in new tab** if you need an independent window.
4. Click **Send Ctrl+Alt+Delete** to send that key combination when needed.

#### 3.4.3. Key Clear

Navigate to **Operations → Key clear**:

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

**Key clear** erases sensitive key material from the system. Because this operation involves sensitive data, the page requires physical-presence verification and does not take effect until the system reboots.

The page consists of the following areas:

- **This operation requires physical presence and system reboot**: Notes that the operation requires on-site confirmation and a system reboot to take effect.
- **Key clear options**: Selects the scope of key material to clear.
- **Clear**: Submits the selected option and opens a confirmation dialog.

Available options:

- **None**: No key clear requested — labeled **Key clear not requested**.
- **Clear all**: Clears all sensitive data controlled by the platform firmware.
- **Clear hypervisor system key**: Signals the hypervisor to clear the system key.
- **Clear all and set genesis IPL** and **Set factory default**: Visible only when logged in as the `service` user.

Clicking **Clear** opens a confirmation dialog: **Warning: This operation is not reversible**. The dialog states that the encryption keys for the selected data will be lost, and the system will be unable to decrypt any data that depends on those keys.

#### 3.4.4. Firmware

Navigate to **Operations → Firmware**:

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

The **Firmware** page displays current firmware versions, lets you switch to a backup image, and lets you upload a new firmware image for update.

The page consists of the following areas:

- **BMC** or **BMC and server**: Displays BMC-related firmware images. When single-file upload is enabled, this section is labeled **BMC and server**.
- **BIOS**: Displays the BIOS firmware image. Shown only when the system is not in single-file upload mode.
- **Running image**: The firmware image currently in use, with its **Version**.
- **Backup image**: The standby firmware image, with its **Version**; a status icon appears if its state is **Warning** or **Critical**.
- **Switch to running**: Promotes the backup image to the running image. This triggers a BMC reboot and can only be performed while the server is powered off.
- **Update firmware**: Uploads a firmware file and begins the update.
- **Image file**: Selects the firmware image file to upload.
- **Update first flash image**: Updates the primary flash image.
- **Update second flash image**: Updates the backup flash image.
- **Save the configuration**: Preserves the current configuration during the update.
- **Do not save the configuration**: Discards the current configuration during the update.
- **Start update**: Begins the firmware update. If no file is selected, the page flags the field as required.

Update procedure:

1. Confirm the server meets the page's prerequisites. If prompted with **Server must be powered off to update firmware**, power off the server first.
2. Select the firmware image file under **Image file**.
3. Choose **Update first flash image** or **Update second flash image** as needed.
4. Choose **Save the configuration** or **Do not save the configuration** as needed.
5. Click **Start update**.
6. Confirm **Update firmware** in the confirmation dialog.
7. Wait for the **Update started** message. Do not power off the device or refresh the page while the update is in progress.
8. Once the update completes, refresh the page as prompted and verify the **Running image** and **Backup image** versions.

Tips:

- The BMC may reboot during the update, temporarily making the web interface unavailable.
- When you select **Switch to running**, the confirmation dialog notes that a BMC reboot is required to boot the backup image.
- In the current implementation, **Image file** is the only upload entry point; there is no separate TFTP configuration section.

#### 3.4.5. Reboot BMC

Navigate to **Operations → Reboot BMC**:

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

**Reboot BMC** restarts the management controller itself. This operation typically does not shut down the host operating system, but the web interface, Redfish endpoint, IPMI network access, and remote console are all temporarily unavailable during the reboot.

The page consists of the following areas:

- **Last BMC reboot**: Shows the timestamp of the most recent BMC reboot; displays `--` if unavailable.
- **Reboot BMC**: Opens a confirmation dialog when clicked.

Procedure:

1. Confirm that no firmware update, virtual media mount, or other critical remote operation is currently in progress.
2. Click **Reboot BMC**.
3. Confirm the action in the **Confirm BMC reboot** dialog.
4. Wait for the BMC to finish rebooting.
5. Reconnect to the BMC web interface and log in again.

Tips:

- The confirmation dialog reads **Are you sure you want to reboot the BMC?**.
- On successful submission, the page displays **Rebooting BMC.**.
- If submission fails, the page displays **Error rebooting BMC.**.

#### 3.4.6. SOL Console

Navigate to **Operations → SOL console**:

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

**SOL console** provides browser-based access to the server's serial port output. On page load, the system automatically establishes a connection to `wss://<BMC address>/console/default` and streams the serial content to the terminal window.

The page consists of the following areas:

- **SOL console redirects the server's serial port output to this window.**: Explains that serial output is redirected to the current window.
- **Status**: Shows the SOL connection state — **Connected** or **Disconnected**.
- **Open in new tab**: Opens the SOL console in a separate window.
- **Serial console window**: Displays the server's serial output and accepts keyboard input.

Procedure:

1. Confirm the server is powered on. If it is not, the page displays **System must be powered on to connect**.
2. Open the **SOL console** page and check **Status**.
3. Once the status reads **Connected**, you can view boot logs or issue commands through the serial window.
4. Click **Open in new tab** if you need an independent window.
5. Close the page or the new window once you're finished.

#### 3.4.7. Server Power Operations

Navigate to **Operations → Server power operations**:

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

**Server power operations** shows the server's current power state and lets you power it on, restart it, shut it down, or configure a one-time boot override.

The page consists of the following areas:

- **Current status**: Displays **Server status** and **Last power operation**.
- **Server status**: One of **On**, **Off**, **Diagnostic mode**, or **Not available**.
- **Last power operation**: The timestamp of the most recent power operation; displays `--` if unavailable.
- **Boot settings**: Configures boot override options. Shown only when the system exposes boot source options.
- **Boot settings override**: Selects the boot source to use for the next boot.
- **Enable one time boot**: Applies the specified boot settings for the next boot only; subsequent boots revert to the default settings.
- **TPM required policy**: When enabled, the system boots only if the TPM is functional.
- **Operations**: Executes power operations on the server.

Power operations:

- **Power on**: Turns on the server. Available only when the server is **Off**.
- **Orderly**: A graceful operation. During a reboot, the operating system shuts down first, then the server restarts; during a shutdown, the operating system shuts down first, then the server powers off. Use this option when the OS is running and able to respond to shutdown or reboot requests.
- **Immediate**: A forced operation. The server reboots or shuts down without waiting for the operating system to shut down, which may cause data corruption.
- **Reboot**: Restarts the server using the selected **Orderly** or **Immediate** method.
- **Shut down**: Powers off the server using the selected **Orderly** or **Immediate** method.

Procedure:

1. Check the server's current state under **Current status**.
2. To change boot settings, select the boot source, one-time boot option, and TPM policy under **Boot settings**, then click **Save**.
3. If the server is powered off, click **Power on**.
4. If the server is powered on, choose **Orderly** or **Immediate**, then click **Reboot** or **Shut down** as appropriate.
5. Confirm the action in the confirmation dialog. The reboot dialog is titled **Server reboot will cause outage**; the shutdown dialog is titled **Server shutdown will cause outage**.

Tips:

- If the page displays **Pending one time boot**, the next boot will use the one-time boot settings.
- If a power operation is already in progress, the page may show no available operations until it completes.
- Users with read-only privileges cannot save settings or perform power operations.

#### 3.4.8. Virtual Media

Navigate to **Operations → Virtual media**:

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

**Virtual media** mounts an image file from the local browser onto the host, commonly used for OS installation, system recovery, or running diagnostic tools.

The page consists of the following areas:

- **Load image from web browser**: Selects and mounts a local image file from the current browser.
- **Virtual media device**: The name of the virtual media device.
- **Add file**: Selects the local image file to mount.
- **Start**: Begins the virtual media mount. Disabled until an image file has been selected.
- **Stop**: Appears once an image is mounted; stops the current virtual media mount.

Procedure:

1. Under **Load image from web browser**, click **Add file**.
2. Select the image file you want to mount.
3. Once the file is selected, click **Start** to begin mounting.
4. After a successful mount, the host detects the virtual media device.
5. Click **Stop** to unmount the media when you're finished.

Tips:

- **Start** remains disabled until an image file is selected.
- If the local image fails to load, the page displays **Error reading file. Closing server.**.
- On a successful unmount, the page displays **Server closed successfully**.

### 3.5. Settings

The **Settings** menu configures core BMC system parameters. Expanding **Settings** reveals the following sub-items:

- **Date and time**: Configure the BMC's date, time, and NTP servers.
- **Network**: Configure BMC network interfaces, hostname, IP address, gateway, and DNS.
- **Power restore policy**: Configure the server's power-on behavior after AC power is restored.
- **SNMP Alerts**: Configure SNMP trap destination addresses.

#### 3.5.1. Date and Time

Navigate to **Settings → Date and time**:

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

**Date and time** lets you view and configure the BMC's date, time, and NTP servers. The page notes at the top that the date and time can be updated based on the local browser's timezone.

The page consists of the following areas:

- **Date**: The BMC's current date.
- **Time**: The BMC's current time.
- **Configure settings**: Configures the date and time.
- **Manual**: Sets the date and time manually, using `YYYY-MM-DD` for the date and `HH:MM` for the time.
- **NTP**: Synchronizes time via NTP servers.
- **Server 1 / Server 2 / Server 3**: NTP server addresses; Server 1 is required.
- **Save settings**: Saves the date and time configuration.

Recommendations:

1. Prefer **NTP** synchronization whenever network connectivity is available.
2. Use an internal enterprise NTP server, or a reliable external NTP server.
3. After changing the time, verify that event log timestamps behave as expected.

#### 3.5.2. Network

Navigate to **Settings → Network**:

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

**Network** configures BMC network settings, including hostname, domain/DNS/NTP toggles, interface status, IPv4 addressing, and static DNS.

The page consists of the following areas:

- **Network settings**: Displays the **Hostname** with an edit control, plus **Use domain name**, **Use DNS servers**, and **Use NTP servers** toggles.
- **Interface tabs**: Switches between network interfaces, such as **eth0**, **eth1**, and **usb0**.
- **Link status / Speed (mbps)**: Displays the current interface's link state and speed.
- **Interface settings**: Displays the current interface's **FQDN** and **MAC address**.
- **IPv4**: Displays the **DHCP** toggle and the IPv4 address table.
- **IPv4 addresses**: Displays **IP address**, **Gateway**, **Subnet mask**, and **Address origin**, and supports **Add static IPv4 address**.
- **Static DNS**: Displays the static DNS address table and supports **Add IP address**.

Common tasks:

1. Click the edit icon under **Network settings** to change the **Hostname**.
2. Toggle **Use domain name**, **Use DNS servers**, and **Use NTP servers** as needed.
3. Switch between the **eth0**, **eth1**, and **usb0** tabs to view different interfaces.
4. Review DHCP-assigned addresses under **IPv4**, or click **Add static IPv4 address** to add a static address.
5. Click **Add IP address** under **Static DNS** to add a DNS server.
6. After changing the IP address, reconnect to the BMC using the new address.

#### 3.5.3. Power Restore Policy

Navigate to **Settings → Power restore policy**:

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

**Power restore policy** determines how the server powers on after AC power is restored.

Available policies:

- **Always on**: The system always powers on when AC power is applied.
- **Always off**: The system always remains powered off when AC power is applied.
- **Last state**: The system returns to whatever power state it was in before the outage.

Click **Save settings** to apply the configuration. On success, the page displays **Power restore policy updated successfully.**.

#### 3.5.4. SNMP Alerts

Navigate to **Settings → SNMP Alerts**:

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

**SNMP Alerts** configures the destination addresses for SNMP trap alerts, forwarding BMC alerts to the specified IP address and port.

The page consists of the following areas:

- **Add destination**: Adds a new SNMP alert destination.
- **Selected rows toolbar: Delete**: Bulk-deletes selected destinations.
- **Table**: Displays **IP address**, **Port**, and a row-level delete action.
- **Add SNMP alert destination**: A dialog for adding a new destination, with **IP address** and **Port** fields.

Common tasks:

1. Click **Add destination**.
2. Enter the **IP address** and **Port** in the dialog.
3. Save to add the destination to the table.
4. Remove entries using the row-level delete action, or select multiple rows for bulk deletion.

### 3.6. Security and Access

The **Security and access** menu manages BMC access control, authentication, security policy, and certificates. Expanding **Security and access** reveals the following sub-items:

- **Sessions**: View and terminate active login sessions.
- **LDAP**: Configure LDAP authentication and role group mappings.
- **User management**: Manage local BMC user accounts and privileges.
- **Policies**: Configure SSH, IPMI, VirtualTPM, RTAD, and web session timeout policies.
- **Certificates**: Manage certificates used by HTTPS, LDAP, and other services.

#### 3.6.1. Sessions

Navigate to **Security and access → Sessions**:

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

**Sessions** lets you review active login sessions and disconnect a specific session when needed.

The page consists of the following areas:

- **Search sessions**: Searches sessions by keyword.
- **Table**: Displays **Session ID**, **Context**, **Username**, **IP address**, and an actions column.
- **Items per page**: Controls how many sessions are shown per page.

Clicking **Disconnect** in the **Actions** column opens a confirmation dialog, noting that the action cannot be undone.

#### 3.6.2. LDAP

Navigate to **Security and access → LDAP**:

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

**LDAP** configures LDAP-based authentication and maps remote groups to local privilege roles.

The page consists of the following areas:

- **LDAP authentication**: Enables or disables LDAP authentication.
- **Secure LDAP using SSL**: Enables secure LDAP. Requires a CA certificate and an LDAP certificate before it can be enabled.
- **Manage SSL certificates**: Links to the Certificates page for managing LDAP-related certificates.
- **Service type**: Selects **OpenLDAP** or **Active Directory**.
- **Server URI**: The LDAP server address. Once secure LDAP is enabled, the URI scheme becomes `ldaps`.
- **Bind DN / Bind password / Base DN**: The LDAP bind account and search base DN.
- **User ID attribute / Group ID attribute**: Optional user and group attribute names.
- **Role groups**: Maps remote groups to local privileges, with support for adding, editing, deleting, and bulk deletion.

#### 3.6.3. User Management

Navigate to **Security and access → User management**:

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

**User management** manages local BMC user accounts, account status, and privilege roles.

The page consists of the following areas:

- **Account policy settings**: Configures account policy, such as maximum failed login attempts, unlock behavior, and session timeout.
- **Add user**: Creates a new user account.
- **Selected rows toolbar**: Applies **Delete**, **Enable**, or **Disable** to selected users.
- **Table**: Displays **Username**, **Privilege**, **Status**, and an actions column.
- **View privilege role descriptions**: View descriptions of **Privilege**, **Administrator**, **Operator**, **ReadOnly**, and **NoAccess**.

When adding or editing a user, the dialog exposes **Account status**, **Username**, **Privilege**, **User password**, and **Confirm user password**.

#### 3.6.4. Policies

Navigate to **Security and access → Policies**:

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

**Policies** configures BMC security access policies.

The page consists of the following areas:

- **BMC shell (via SSH)**: Allows shell access via the BMC's SSH port (22).
- **Network IPMI (out-of-band IPMI)**: Enables or disables network IPMI access.
- **VirtualTPM**: Enables or disables the VirtualTPM security setting.
- **RTAD**: Enables or disables the Remote Trusted Attestation Daemon.
- **WEB Session Timeout**: Configures the web session timeout, with common options including **30 Minutes**, **1 Hour**, **2 Hours**, **4 Hours**, **8 Hours**, and **1 Day**.

Enabling or disabling certain policies triggers a confirmation dialog.

#### 3.6.5. Certificates

Navigate to **Security and access → Certificates**:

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

**Certificates** manages the certificates used by the BMC's HTTPS interface, LDAP, and CA.

The page consists of the following areas:

- **Generate CSR**: Generates a certificate signing request.
- **Add new certificate**: Uploads a new certificate.
- **Table**: Displays **Certificate**, **Issued by**, **Issued to**, **Valid from**, **Valid until**, and an actions column.
- **Actions**: The HTTPS certificate typically supports **Replace**; the LDAP Certificate and CA Certificate support **Delete** or re-adding.

When a certificate has expired or is nearing expiration, the page displays a warning banner. Generating a CSR or uploading a certificate opens a dialog in which you select the certificate type and provide or upload the corresponding content.

### 3.7. Resource Management

The **Resource management** menu provides access to server resource controls. Currently, its main sub-item is:

- **Power**: View current power consumption and configure the server's power cap.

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

#### 3.7.1. Power

Navigate to **Resource management → Power**:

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

**Power** shows the server's current power consumption and, on supported platforms, lets you configure a power cap. This is commonly used for data center power budgeting, thermal planning, and capacity management.

The page consists of the following areas:

- **Current power consumption**: Displays current power draw in watts, or an unavailable state if it cannot be read.
- **Power cap setting**: The **Apply power cap** toggle enables or disables the power cap input.
- **Power cap value (in watts)**: Sets the power cap, within the allowed range of **1** to **10000**.
- **Save**: Saves the power cap configuration.

Recommendations:

1. Confirm performance requirements before setting a power cap.
2. Avoid setting the cap too low, as this can throttle CPU frequency and degrade system performance.
3. After making changes, monitor **Sensors**, **Event logs**, and workload behavior.
4. For large-scale deployments, maintain a consistent record of the power policy applied to each device.

## 4. Help and Support

### 4.1. Frequently Asked Questions

**Q: I forgot my password. What should I do?**
A: Contact your administrator to reset the password. If you are the sole administrator, you may need to reset the BMC through physical access.

**Q: The page isn't rendering correctly, or it's loading slowly.**
A:

- Clear your browser cache and cookies.
- Try a different browser.
- Check your network connection.
- Refresh the page (F5).

**Q: I can't control the server's power state.**
A:

- Confirm your account has sufficient privileges.
- Check the server's physical power connections.
- Review the event logs for detailed error information.

**Q: A sensor is reporting an abnormal value.**
A:

- Refresh the page to get the latest reading.
- A persistent abnormal reading may indicate a hardware issue.
- Check the event logs.
- Contact technical support if the issue persists.

**Q: My session times out too frequently.**
A:

- Increase the session timeout value under Settings.
- Check the stability of your network connection.

### 4.2. Security Recommendations

Keep your BMC secure:

1. **Change the default password immediately** — this should be the first thing you do after your initial login.
2. **Use a strong password** — at least 8 characters, combining uppercase, lowercase, numbers, and special characters.
3. **Rotate passwords regularly** — every 3 to 6 months is recommended.
4. **Log out properly** — click Log out when finished; don't just close the browser tab.
5. **Never share accounts** — each user should have their own account, for auditability and traceability.
6. **Review the user list periodically** — remove unused accounts and confirm that all remaining accounts are authorized.
7. **Keep firmware up to date** — check for and apply security updates regularly.

### 4.3. Getting Further Help

Contact support:

- Refer to documentation provided by your hardware vendor.
- Contact your system administrator.
- Visit the OpenBMC community: https://discord.gg/69Km47zH98

Learning resources:

- OpenBMC official documentation: https://github.com/openbmc/docs
- Your hardware vendor's support site

## 5. Quick Reference

### 5.1. Common Tasks

| Task | Location | Notes |
|------|------|------|
| View server status | Overview | Visible on the home page |
| Power on / off | Server power operations | Choose an operation and confirm |
| Check temperature | Sensors | Look for temperature sensors |
| View logs | Event logs | Review historical events |
| View POST codes | POST code logs | Diagnose boot hangs |
| Change password | User menu → Profile | Rotate regularly |
| Add a user | User management | Requires administrator privileges |
| Set the time | Settings → Date and time | Configure NTP or set manually |
| Configure network | Settings → Network | Change IP address and related settings |
| Update firmware | Firmware | Proceed with caution |
| Reboot the BMC | Reboot BMC | Restarts the management controller only |
| Manage sessions | Sessions | View or terminate login sessions |
| Configure policies | Policies | Set security access rules |
| Manage certificates | Certificates | Replace HTTPS or CA certificates |
| Manage power | Power | View consumption and configure the power cap |
| Log out | User menu → Log out | When you're finished |

### 5.2. Status Indicators

| Icon / Color | Meaning |
|-----------|------|
| 🟢 Green / ✅ | Normal, running |
| 🟡 Yellow / ⚠️ | Warning, needs attention |
| 🔴 Red / ❌ | Error, critical issue |
| ⚪ Gray / ⭕ | Off, not running |
| 🔵 Blue / ℹ️ | Informational |

