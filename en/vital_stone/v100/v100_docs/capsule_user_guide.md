---
title: Capsule User Guide - Firmware Update
sidebar_position: 5
---

# Capsule User Guide - Firmware Update

## 1. Feature Overview

The Capsule Firmware Update feature enables in-system firmware updates from the BIOS Setup interface by using a **unified update package** (`.cap`). Version 2.0 introduces **runtime policy selection**, allowing users to select the update scope and configuration handling in BIOS Setup without having to distinguish among multiple update package files.

### 1.1.  Improvements in v2.0 Compared with v1.0

| Item | v1.0 | v2.0 |
|------|------|------|
| Number of update packages | 4, differentiated by policy | 1 unified package |
| Policy selection method | Select a different `.cap` file | Select from a BIOS Setup drop-down menu |
| User interaction complexity | Requires understanding file-name conventions | Direct selection in the user interface |
| Release process | Build four capsules | Build one capsule |

---

## 2. Prerequisites

1. Obtain the firmware update package for the target platform from an official source. The v2.0 update process requires only one `.cap` file.
2. Copy the update package to a USB drive or another storage device recognized by the BIOS.
3. Ensure that the system is connected to a stable power source. **Loss of power during an update can corrupt the firmware.**

---

## 3. Update Procedure

### 3.1. Step 1: Enter BIOS Setup

Press `F2` or `Esc` during system startup to enter BIOS Setup.

### 3.2. Step 2: Open the Firmware Update Menu

From the main screen, select `Firmware Update`:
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

### 3.3. Step 3: Select an Update Policy

The Firmware Update menu provides two configuration options:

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

**Update Scope:**

- **Full System**: Updates all firmware components: the boot firmware, DDR training firmware, and main firmware.
- **BIOS Only**: Updates only the main firmware (UEFI and OpenSBI). This option completes faster and has lower risk.

**BIOS Settings:**

- **Keep Current Settings**: Retains the existing BIOS configuration, including boot order and performance settings.
- **Reset to Defaults**: Restores the factory-default BIOS configuration.

### 3.4. Step 4: Select the Update Package and Confirm

After selecting the policy, click `Select Capsule File and Update`. The system opens a file browser:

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

After you select the `.cap` file, the system displays a confirmation dialog showing the selected update policy:

```
/-------------------------------------------------\
|  Are you sure you want to update the firmware?  |
|Update: Full System | Settings: Reset to Defaults|
\-------------------------------------------------/
```

Press `Enter` to begin the update, or press `Esc` to cancel.

### 3.5. Step 5: Wait for the Update to Complete

When the update begins, a progress bar is displayed:

```
/--------------------------------------------------\
|         Firmware update is in progress,          |
|   please DO NOT shut down or reset the system    |
|--------------------------------------------------|
|    36% [************++++++++++++++++++++++++]    |
\--------------------------------------------------/
```

> **Important:** Do not remove power, shut down, or reset the system while the update is in progress. Doing so can corrupt the firmware.

### 3.6. Step 6: Automatic Restart After Update Completion

After a successful update, the system displays a countdown and restarts automatically:

```
/-----------------------------------------------------\
|       Firmware update completed successfully.       |
|System will reboot in 10 seconds. Press ESC to cancel.|
\-----------------------------------------------------/
```

- Allow the countdown to expire to restart the system and load the new firmware.
- Press `Esc` to cancel the automatic restart and restart the system manually.

---

## 4. Update Policy Combinations

Version 2.0 combines the two options to provide four update policies:

| Update Scope | BIOS Settings | Result |
|-------------|---------------|------|
| Full System | Keep Current Settings | Updates all components while retaining user settings |
| Full System | Reset to Defaults | Updates all components and restores factory defaults |
| BIOS Only | Keep Current Settings | Updates only the main firmware while retaining user settings |
| BIOS Only | Reset to Defaults | Updates only the main firmware and restores factory defaults |

### 4.1. Partitions Affected by Each Policy

| Firmware Component | Full+Keep | Full+Reset | BIOS+Keep | BIOS+Reset |
|---------|:---------:|:----------:|:---------:|:----------:|
| Boot firmware (FSBL) | Update | Update | Skip | Skip |
| DDR training firmware (x4) | Update | Update | Skip | Skip |
| Main firmware (UEFI + OpenSBI) | Update | Update | Update | Update |
| SPL environment variables | Skip | Reset | Skip | Reset |
| UEFI variable store | Skip | Reset | Skip | Reset |

### 4.2. Usage Scenarios

**Routine firmware update**: Full System + Keep Current Settings

- This is the most common update method. It updates all firmware components while retaining your BIOS settings.

**Recover from boot failures or incorrect configuration**: Full System + Reset to Defaults

- Use this option if the system cannot boot normally or BIOS settings are incorrect. It is equivalent to restoring factory defaults and updating the firmware.

**Update only UEFI/OpenSBI when the boot firmware is unchanged**: BIOS Only + Keep Current Settings

- Use this option when the release notes explicitly state that only the main firmware is updated. It completes faster and has lower risk.

**BIOS settings format change**: BIOS Only + Reset to Defaults or Full System + Reset to Defaults

- Use one of these options when the release notes indicate that variable formats are incompatible and the configuration must be cleared.

### 4.3. Selecting a Policy

```
Do you need to update the boot firmware or DDR training firmware?
	├── Yes: Select "Full System" for Update Scope.
	└── No:  Select "BIOS Only" for Update Scope.

Do you need to retain the current BIOS settings?
	├── Yes: Select "Keep Current Settings" for BIOS Settings.
	└── No:  Select "Reset to Defaults" for BIOS Settings.
```

---

## 5. Precautions

- The update package must be obtained from an official source. The system rejects unofficial or platform-mismatched packages through PKCS#7 signature verification.
- Selecting `Reset to Defaults` clears all custom BIOS settings, including the boot order.
- Loss of power during an update can corrupt the firmware. Contact technical support for recovery assistance.
- You do **not** need to press `F10` after selecting the policy. Click `Select Capsule File and Update`; the system saves the selected policy automatically.

---

## 6. Frequently Asked Questions

**Q: What should I do if the update fails after I select a file?**

Verify that the update package is intended for the current platform model, then download it again from an official source.

**Q: Why were all BIOS settings lost after the update?**

Verify whether `Reset to Defaults` was selected during the update. If so, re-enter BIOS Setup and configure the required options.

**Q: The progress bar is stuck at a certain percentage. What should I do?**

Wait for the update to finish. Some partitions take longer to write, which is normal. If the progress does not change for more than 30 minutes, contact technical support.

**Q: Can the four `.cap` files from v1.0 still be used?**

The v2.0 firmware is compatible with legacy `.cap` files; however, use of the new unified update package is recommended. The update policy for legacy packages is determined by their embedded configuration and is not affected by the UI options.

**Q: Do I need to press F10 after selecting a policy?**

No. Click `Select Capsule File and Update`. The system saves your selection automatically before beginning the update.
