---
title: PXE User Guide
sidebar_position: 8
---

# PXE User Guide

## 1. PXE Server Setup Guide

### 1.1. Overview

This part describes how to set up a PXE network boot environment for a V100 RISC-V server, enabling target machines to boot over the network and install an operating system.

A PXE environment consists of three core services (TFTP and DHCP may be implemented in different ways; the first two steps are for reference only):


| Service | Purpose | Port |
|---------|---------|------|
| DHCP | Assigns IP addresses and informs the client of the TFTP server address and boot file path | UDP 67/68 |
| TFTP | Provides boot files (GRUB EFI, kernel, and initrd) | UDP 69 |
| HTTP/NFS | Provides the operating system installation source (package repository) | TCP 80 / TCP 2049 |

---

### 1.2. Requirements

- PXE server operating system: CentOS 7/8, Ubuntu 20.04 or later, or other mainstream Linux distribution
- Network: The PXE server and target machines must be on the same Layer 2 network segment, or a DHCP relay must be reachable
- Storage: At least 10 GB (for ISO images, the kernel, initrd, and other files)
- Required files:
  - `BOOTRISCV64.EFI` — GRUB bootloader (must include the TFTP network module)
  - `vmlinuz` — Linux kernel
  - `initrd.img` — Initial RAM disk
  - Operating system ISO or package repository

---

### 1.3. Step 1: Install the TFTP Service

TFTP is used to provide boot files to PXE clients.

#### 1.3.1. CentOS/RHEL

```bash
# Install tftp-server
sudo yum install -y tftp-server xinetd

# Edit the xinetd configuration
sudo vi /etc/xinetd.d/tftp
```

Configuration:

```ini
service tftp
{
    socket_type     = dgram
    protocol        = udp
    wait            = yes
    user            = root
    server          = /usr/sbin/in.tftpd
    server_args     = -s /data/tftp
    disable         = no
    per_source      = 11
    cps             = 100 2
    flags           = IPv4
}
```

```bash
# Start the service
sudo systemctl enable xinetd
sudo systemctl restart xinetd

# Alternatively, use the systemd socket method (recommended)
sudo systemctl enable tftp.socket
sudo systemctl start tftp.socket
```

If you use the systemd socket method, you must change the TFTP root directory. Create an override file:

```bash
sudo systemctl edit tftp.service
```

Add the following content to change the root directory to `/data/tftp`:

```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/in.tftpd -s /data/tftp
```

#### 1.3.2. Ubuntu/Debian

```bash
# Install tftpd-hpa
sudo apt update && sudo apt install -y tftpd-hpa

# Edit the configuration
sudo vi /etc/default/tftpd-hpa
```

Configuration:

```ini
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/data/tftp"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

```bash
# Start the service
sudo systemctl enable tftpd-hpa
sudo systemctl restart tftpd-hpa
```

#### 1.3.3. Create the TFTP Root Directory

```bash
sudo mkdir -p /data/tftp
sudo chmod 755 /data/tftp
```

#### 1.3.4. Verify the TFTP Service

```bash
# Confirm that the port is listening
sudo ss -ulnp | grep :69

# Create a test file
echo "tftp test" | sudo tee /data/tftp/test.txt

# Test the download locally
sudo yum install -y tftp  # CentOS
# Or sudo apt install -y tftp-hpa  # Ubuntu
tftp 127.0.0.1 -c get test.txt && cat test.txt
```

---

### 1.4. Step 2: Configure the DHCP Service

The DHCP service assigns IP addresses to PXE clients and uses Options 66 and 67 to advertise the TFTP server address and boot file path.

#### 1.4.1. Option A: Network Device Configuration (Recommended)

If a switch or router on the network segment already provides DHCP service, add the PXE-related configuration directly on the device; no additional DHCP deployment is required on the PXE server.

Huawei/H3C switch example:

```
[Switch] dhcp server ip-pool pxe-pool
[Switch-ip-pool] network 10.0.92.0 mask 255.255.255.0
[Switch-ip-pool] gateway-list 10.0.92.1
[Switch-ip-pool] next-server 10.0.92.134
[Switch-ip-pool] option 66 ip-address 10.0.92.134
[Switch-ip-pool] option 67 ascii /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI
```

Cisco IOS example:

```
ip dhcp pool PXE
 network 10.0.92.0 255.255.255.0
 default-router 10.0.92.1
 next-server 10.0.92.134
 bootfile /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI
```

| DHCP Option | Purpose | Example Value |
|-------------|---------|---------------|
| Option 66 (Next Server) | IP address of the TFTP server | 10.0.92.134 |
| Option 67 (Boot Filename) | Path of the GRUB boot file on the TFTP server | /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI |

#### 1.4.2. Option B: dnsmasq Proxy Mode

If the existing DHCP server configuration cannot be modified, deploy dnsmasq in Proxy DHCP mode on the PXE server. It supplements PXE boot information only and does not assign IP addresses, so it does not conflict with the existing DHCP server.

```bash
# Install dnsmasq
sudo yum install -y dnsmasq   # CentOS
# Or sudo apt install -y dnsmasq  # Ubuntu

# Create a configuration file
sudo tee /etc/dnsmasq.d/pxe-proxy.conf << 'EOF'
# Disable DNS to avoid a port conflict
port=0

# Listening interface (change to the actual interface name)
interface=eth0

# Proxy mode: do not assign IP addresses; only supplement PXE boot information
dhcp-range=10.0.92.0,proxy

# Boot file path (equivalent to Option 67)
dhcp-boot=/v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI

# Enable the built-in TFTP server
enable-tftp
tftp-root=/data/tftp

# Debug logging
log-dhcp
EOF

# Start the service
sudo systemctl enable dnsmasq
sudo systemctl restart dnsmasq
```

How Proxy mode works:

```
PXE client broadcasts DHCP Discover
    │
    ├─► Existing DHCP server responds and assigns an IP address
    │
    └─► dnsmasq (Proxy) responds and supplements the TFTP address and boot file path
```

> **Note:** Proxy mode requires an existing, functioning DHCP server on the network segment. If no DHCP server is present on the segment, use full mode by changing `dhcp-range=10.0.92.0,proxy` to `dhcp-range=10.0.92.200,10.0.92.250,255.255.255.0,12h`.

#### 1.4.3. Option C: ISC DHCP Server (Full DHCP)

If no DHCP service is available on the network segment, deploy a full DHCP service on the PXE server:

```bash
# Install
sudo yum install -y dhcp   # CentOS
# Or sudo apt install -y isc-dhcp-server  # Ubuntu

# Edit the configuration
sudo vi /etc/dhcp/dhcpd.conf
```

Configuration:

```conf
subnet 10.0.92.0 netmask 255.255.255.0 {
    range 10.0.92.200 10.0.92.250;
    option routers 10.0.92.1;
    option subnet-mask 255.255.255.0;
    next-server 10.0.92.134;
    filename "/v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI";
}
```

```bash
sudo systemctl enable dhcpd
sudo systemctl restart dhcpd
```

> **Warning:** Do not run two DHCP servers that assign IP addresses on the same network segment, as this may cause address conflicts. Before deployment, verify that no other DHCP service is operating on the segment.

---

### 1.5. Step 3: Prepare the GRUB Boot Files

GRUB is a key component of the PXE boot chain. Because V100 uses the RISC-V architecture, the GRUB file must use the `riscv64-efi` format.

#### 1.5.1. Key Requirements

The GRUB EFI file **must include the TFTP network module**. If the network module is missing, GRUB will be unable to read `grub.cfg`, the kernel files over TFTP after startup and will drop directly to the `grub>` command line.

#### 1.5.2. Extract from a Distribution ISO

Most distribution ISOs include `BOOTRISCV64.EFI`, which can be used directly:

```bash
# Mount the ISO
sudo mkdir -p /mnt/iso
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /mnt/iso

# Extract the GRUB EFI file
cp /mnt/iso/EFI/BOOT/BOOTRISCV64.EFI /data/tftp/v100/ubuntu/EFI/BOOT/

sudo umount /mnt/iso
```

> **Tip:** GRUB build configurations vary by distribution. If the extracted GRUB image cannot access TFTP after booting and reports `disk tftp,... not found`, the required network modules may be missing. In this case, manually build a GRUB image that includes these modules.

#### 1.5.3. Package GRUB Manually (Including Network Modules)

If the GRUB provided by the distribution lacks network modules, use `grub-mkimage` to repackage it:

```bash
# Install the GRUB tools in a RISC-V environment
sudo apt install grub-efi-riscv64-bin   # Ubuntu/Debian

# Package GRUB EFI and compile the required modules into the core image
grub-mkimage -O riscv64-efi \
    -o /data/tftp/v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI \
    -p /EFI/BOOT \
    efinet net tftp boot linux normal configfile \
    serial terminal echo test ls cat part_gpt part_msdos fat ext2 search
```

Parameter descriptions:

| Parameter | Description |
|-----------|-------------|
| `-O riscv64-efi` | Output format: RISC-V 64-bit EFI |
| `-o <path>` | Output file path |
| `-p /EFI/BOOT` | Prefix path at which GRUB searches for grub.cfg after startup |
| Module list | `efinet net tftp` are the required network modules |

#### 1.5.4. Verify the GRUB Network Modules

After PXE boot enters the `grub>` command line, run the following commands to verify the modules:

```
grub> insmod efinet
grub> insmod net
grub> insmod tftp
```

- No errors → The modules are available. Run `net_bootp` to obtain network settings and then access TFTP.
- `error: file not found` → The modules are not built in. Repackage GRUB.

---

### 1.6. Step 4: Configure grub.cfg

`grub.cfg` is the GRUB configuration file; it defines the boot menu and kernel loading parameters.

#### 1.6.1. Determine the grub.cfg Location

GRUB uses the `prefix` parameter defined during compilation to determine where to find `grub.cfg`. At the `grub>` command line, run `set` to view the `prefix` variable:

```
grub> set
prefix='(tftp,10.0.92.134)/EFI/BOOT'
```

The preceding example indicates that GRUB will look for the configuration file at `/EFI/BOOT/grub.cfg` on the TFTP server, corresponding to `/data/tftp/EFI/BOOT/grub.cfg` on the server.

#### 1.6.2. grub.cfg Example

```bash
cat > /data/tftp/v100/ubuntu/EFI/BOOT/grub.cfg << 'EOF'
set timeout=60
set default=0

serial --speed=115200
terminal_input console serial
terminal_output console serial

menuentry 'Install openEuler 24.03-LTS-SP3 RVA23' {
    linux /v100/openeuler/images/pxeboot/vmlinuz ip=dhcp \
        console=ttyS0,115200 earlycon=sbi \
        inst.repo=http://10.0.92.134/openeuler/ \
        inst.geoloc=0 systemd.default_timeout_start_sec=600
    initrd /v100/openeuler/images/pxeboot/initrd.img
}

menuentry 'Install Ubuntu 26.04 RISCV64' {
    linux /v100/ubuntu/images/pxeboot/vmlinuz ip=dhcp \
        console=ttyS0,115200 earlycon=sbi \
        root=/dev/ram0 ramdisk_size=1500000 \
        url=http://10.0.92.134/ubuntu-26.04-live-server-riscv64.iso
    initrd /v100/ubuntu/images/pxeboot/initrd.img
}
EOF
```

Key parameter descriptions:

| Parameter | Description |
|-----------|-------------|
| `serial --speed=115200` | Enables serial output at 115200 baud |
| `terminal_input/output` | Supports both console and serial output |
| `ip=dhcp` | Obtains network configuration through DHCP after the kernel starts |
| `console=ttyS0,115200` | Sends kernel log output to the serial port |
| `earlycon=sbi` | RISC-V early console, using output through SBI |
| `inst.repo=` | Installation source address for openEuler/RHEL-based distributions |
| `url=` | Ubuntu Live Server ISO download address |

> **Important:** The kernel and initrd file names in `grub.cfg` must match the actual file names on the TFTP server exactly, including case.

---

### 1.7. Step 5: Prepare the Kernel and initrd

Extract the kernel and initrd files from the operating system ISO and place them in the TFTP directory:

```bash
# Create the directory structure
mkdir -p /data/tftp/v100/ubuntu/EFI/BOOT
mkdir -p /data/tftp/v100/ubuntu/images/pxeboot
mkdir -p /data/tftp/v100/openeuler/images/pxeboot

# Extract from the Ubuntu ISO
sudo mount -o loop ubuntu-26.04-live-server-riscv64.iso /mnt/iso
cp /mnt/iso/casper/vmlinuz /data/tftp/v100/ubuntu/images/pxeboot/
cp /mnt/iso/casper/initrd /data/tftp/v100/ubuntu/images/pxeboot/initrd.img
sudo umount /mnt/iso

# Extract from the openEuler ISO
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /mnt/iso
cp /mnt/iso/images/pxeboot/vmlinuz /data/tftp/v100/openeuler/images/pxeboot/
cp /mnt/iso/images/pxeboot/initrd.img /data/tftp/v100/openeuler/images/pxeboot/
sudo umount /mnt/iso
```

#### 1.7.1. Final Directory Structure

```
/data/tftp/
├── v100/
│   ├── ubuntu/
│   │   ├── EFI/BOOT/
│   │   │   ├── BOOTRISCV64.EFI        ← GRUB bootloader (with network modules)
│   │   │   └── grub.cfg               ← GRUB configuration file
│   │   └── images/pxeboot/
│   │       ├── vmlinuz                 ← Ubuntu kernel
│   │       └── initrd.img              ← Ubuntu initrd
│   └── openeuler/
│       └── images/pxeboot/
│           ├── vmlinuz                 ← openEuler kernel
│           └── initrd.img              ← openEuler initrd
```

---

### 1.8. Step 6: Configure the Installation Source (HTTP/NFS)

After the kernel starts, the operating system installer must obtain software packages over the network. HTTP and NFS are the two common options.

#### 1.8.1. Option A: HTTP Installation Source

```bash
# Install the HTTP server
sudo yum install -y httpd    # CentOS
# Or sudo apt install -y apache2  # Ubuntu

# Mount the ISO in the HTTP directory
sudo mkdir -p /var/www/html/openeuler
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /var/www/html/openeuler

# Start the HTTP service
sudo systemctl enable httpd
sudo systemctl restart httpd
```

Corresponding kernel parameters in grub.cfg:

```
# openEuler
inst.repo=http://10.0.92.134/openeuler/

# Ubuntu (download the ISO directly)
url=http://10.0.92.134/ubuntu-26.04-live-server-riscv64.iso
```

#### 1.8.2. Option B: NFS Installation Source

NFS is suitable for local-area-network environments and is more efficient than downloading an entire ISO over HTTP.

```bash
# Install the NFS service
sudo yum install -y nfs-utils   # CentOS
# Or sudo apt install -y nfs-kernel-server  # Ubuntu

# Mount the ISO
sudo mkdir -p /data/nfs/v100/openeuler
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /data/nfs/v100/openeuler

# Configure the NFS export
echo "/data/nfs/v100/openeuler *(ro,sync,no_root_squash)" | sudo tee -a /etc/exports

# Apply the export configuration and start the service
sudo exportfs -ra
sudo systemctl enable nfs-server
sudo systemctl restart nfs-server
```

Corresponding kernel parameters in grub.cfg:

```
# openEuler NFS installation source
inst.repo=nfs:10.0.92.134:/data/nfs/v100/openeuler/
```

#### 1.8.3. Verify the Installation Source

```bash
# Verify HTTP
curl -I http://10.0.92.134/openeuler/.treeinfo

# Verify NFS
showmount -e 10.0.92.134
```

---

### 1.9. Firewall Configuration

Ensure that the PXE-related ports are not blocked by the firewall:

```bash
# CentOS/RHEL (firewalld)
sudo firewall-cmd --permanent --add-service=tftp
sudo firewall-cmd --permanent --add-service=dhcp
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-port=4011/udp   # ProxyDHCP
sudo firewall-cmd --reload

# Ubuntu (ufw)
sudo ufw allow 69/udp    # TFTP
sudo ufw allow 67/udp    # DHCP
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 2049/tcp  # NFS
sudo ufw allow 4011/udp  # ProxyDHCP
```

Alternatively, temporarily disable the firewall for testing:

```bash
sudo systemctl stop firewalld   # CentOS
sudo ufw disable                # Ubuntu
```

---

### 1.10. Troubleshooting

#### 1.10.1. DHCP Phase Failure

| Symptom | Possible Cause | Troubleshooting Method |
|---------|----------------|------------------------|
| PXE client times out with no response | DHCP service is not running or the network is unreachable | `sudo systemctl status dhcpd` / Check the network cable |
| IP address obtained but no PXE information | Options 66/67 are not configured | Check next-server and filename in the DHCP configuration |
| Incorrect boot file path obtained | Typo in the Option 67 path | Compare the path with the actual file location in the TFTP directory |

#### 1.10.2. TFTP Phase Failure

| Symptom | Possible Cause | Troubleshooting Method |
|---------|----------------|------------------------|
| Boot file download fails | TFTP service is not running or the path is incorrect | `ss -ulnp \| grep :69`; verify that the file exists |
| File size is 0 bytes | File permission issue | Run `chmod 644` to ensure that the TFTP user can read the file |

#### 1.10.3. GRUB Phase Failure

| Symptom | Possible Cause | Troubleshooting Method |
|---------|----------------|------------------------|
| Drops to the `grub>` command line | Incorrect grub.cfg path or GRUB cannot access TFTP | Run `set` to view prefix and verify the grub.cfg location |
| `disk 'tftp,...' not found` | GRUB lacks the network modules | Repackage GRUB with `grub-mkimage` |
| `File not found` | File names in grub.cfg do not match the actual names | Compare file names in the TFTP directory (case-sensitive) |

#### 1.10.4. Kernel Loading Phase Failure

| Symptom | Possible Cause | Troubleshooting Method |
|---------|----------------|------------------------|
| Long delay with no output after selecting a menu entry | Large file transfer via TFTP (normal) | Wait 1–3 minutes |
| Kernel panic | initrd and kernel versions do not match | Ensure vmlinuz and initrd come from the same ISO |
| No serial output | Incorrect console parameter | Verify that `console=ttyS0,115200` matches the actual serial port |

#### 1.10.5. General Debugging Commands

```bash
# View TFTP transfer logs
sudo journalctl -u tftp -f
# Or
tail -f /var/log/messages | grep tftp

# View DHCP logs
sudo journalctl -u dhcpd -f
# Or view dnsmasq logs
sudo journalctl -u dnsmasq -f

# Capture packets to analyze the PXE process
sudo tcpdump -i eth0 -n port 67 or port 68 or port 69 -vv
```

---

## 2. PXE Network Boot

### 2.1. Overview

The Preboot Execution Environment (PXE) network boot feature enables the V100 server to boot an operating system installer over the network, eliminating the need for local installation media such as a USB flash drive or optical disc. It is suitable for mass deployment, diskless boot, and remote installation scenarios.

---

### 2.2. Prerequisites

1. Ensure that at least one network interface on the V100 server is connected by Ethernet cable to a network segment on which PXE services have been configured.
2. The network segment must provide the following services (typically configured beforehand by the IT administrator):
   - **DHCP server** — Assigns an IP address and provides PXE boot information (Options 66 and 67).
   - **TFTP server** — Provides boot files (GRUB EFI, kernel, and initrd).
   - **Installation source** (HTTP/NFS) — Provides the operating system installation packages.
3. Confirm the MAC address of the target network interface (it can be viewed in the Boot Manager in BIOS Setup).

---

### 2.3. Procedure

#### 2.3.1. Step 1: Enter BIOS Setup

At startup, press `Del` or `F2` to enter the BIOS Setup interface:

```
/------------------------------------------------------------------------------\
|                             BIOS Setup Utility                               |
\------------------------------------------------------------------------------/

                                                         This selection will
 > System Information                                    take you to the Boot
 > Boot Manager Configuration                            Manager
 > BMC Configuration
 > Network Stack Configuration
 > Chipset Configuration
 > ACPI Configuration
 > Device Manager
 > Boot Manager
 > Boot Maintenance Manager

   Select Language            <English>

   System Date                [01/05/2025]
   System Time                [03:08:42]

/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

#### 2.3.2. Step 2: Verify the Network Stack Configuration

Enter **Network Stack Configuration** and verify the following options (configure them according to the actual network environment):

```
/------------------------------------------------------------------------------\
|                         Network Stack Configuration                          |
\------------------------------------------------------------------------------/

                                                         Enabled or disabled
   Network Stack              <Enabled>                  the UEFI network
    IPv4 PXE Support          <Enabled>                  stack support.
    IPv6 PXE Support          <Disabled>
    IPv4 HTTP Support         <Disabled>
    IPv6 HTTP Support         <Disabled>

/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

| Option | Recommended Value | Description |
|--------|-------------------|-------------|
| Network Stack | Enabled | Enables the UEFI network protocol stack, which is required for PXE boot |
| IPv4 PXE Support | Enabled | Enables PXE boot support over IPv4 |
| IPv6 PXE Support | Disabled | Keep this option disabled unless IPv6 is required in the network environment |
| IPv4 HTTP Support | Disabled | This option enables HTTP Boot, which is unrelated to PXE; enable it only if required |
| IPv6 HTTP Support | Disabled | Same as above |

> **Important:** Press `F10` to save and exit after changing the configuration. The settings take effect only after they are saved.

#### 2.3.3. Step 3: Select PXE Boot

Return to the main menu, enter **Boot Manager**, and select the PXE boot entry for the applicable network interface:

```
/------------------------------------------------------------------------------\
|                                Boot Manager                                  |
\------------------------------------------------------------------------------/

                                                         Device Path :
   Boot Manager Menu                                     PciRoot(0x3)/Pci(0x0,0
                                                         x0)/Pci(0x0,0x1)/MAC(6
   Ubuntu                                                CB311B68445,0x1)/IPv4(
   UEFI INTEL SSDPF2KX019XZ PHAO332500Y11P9SGN 1         0.0.0.0,0x0,DHCP,0.0.0
   UEFI INTEL SSDPF2KX019XZ PHAO3303017G1P9SGN 1         .0,0.0.0.0,0.0.0.0)
   UEFI PXEv4 (MAC:6CB311B68444)
   UEFI PXEv4 (MAC:6CB311B68445)
   UEFI USB Disk 3.2 FC0670F940958
   UEFI Shell
   UEFI Misc Device
   UEFI 128GB SSD AB019Q03400010

   Use the <^> and <v> keys to choose a boot option,
   the <Enter> key to select a boot option, and the

/------------------------------------------------------------------------------\
|                         F9=Reset to Defaults      F10=Save                   |
| ^v=Move Highlight       <Enter>=Select Entry      Esc=Exit                   |
\------------------------------------------------------------------------------/
```

Select **UEFI PXEv4 (MAC:xxxxxxxxxxxx)** and press `Enter` to start PXE network boot.

> The **Device Path** on the right identifies the MAC address of the network interface associated with the boot entry, allowing you to verify that the correct interface is being used.

#### 2.3.4. Step 4: Wait for DHCP and File Downloads

After PXE boot is selected, the system automatically performs the following sequence:

1. **DHCP phase** — Obtains an IP address through the DHCP protocol (`Discover → Offer → Request → Ack`) and receives the TFTP server address (Option 66) and boot file path (Option 67) from the DHCP server.
2. **TFTP download phase** — Downloads the GRUB bootloader (`BOOTRISCV64.EFI`) from the TFTP server according to the information provided by DHCP.
3. **GRUB startup** — Automatically executes GRUB after the download completes. GRUB then loads the configuration file (`grub.cfg`) from TFTP.

This process typically completes within a few seconds. If the system remains unresponsive for an extended period, check the network connection and verify that the DHCP and TFTP services are operating correctly.

#### 2.3.5. Step 5: Select the Operating System to Install

When the download completes, the GRUB boot menu is displayed automatically:

```
GNU GRUB  version 2.14

   Install openEuler 24.03-LTS-SP3 RVA23
   Install Ubuntu 26.04 RISCV64



   Use the ↑ and ↓ keys to select which entry is highlighted.
   Press enter to boot the selected OS.
```

Use the arrow keys to select the target operating system and press `Enter` to confirm. GRUB downloads the kernel and initrd files over TFTP, and the operating system installer is then launched.

> The kernel and initrd files are relatively large (approximately 100 MB). TFTP transfer may take 1–3 minutes. It is normal for no progress indicator to be displayed during this time.

---

### 2.4. PXE Boot Process Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  V100 powers on                                                 │
│    │                                                            │
│    ▼                                                            │
│  UEFI firmware initialization                                  │
│    │                                                            │
│    ▼                                                            │
│  Boot Manager → Select UEFI PXEv4                              │
│    │                                                            │
│    ▼                                                            │
│  DHCP obtains IP address, TFTP server address, and boot path    │
│    │                                                            │
│    ▼                                                            │
│  TFTP downloads BOOTRISCV64.EFI (GRUB)                        │
│    │                                                            │
│    ▼                                                            │
│  GRUB loads grub.cfg → Displays boot menu                      │
│    │                                                            │
│    ▼                                                            │
│  TFTP downloads vmlinuz and initrd.img                         │
│    │                                                            │
│    ▼                                                            │
│  Linux kernel starts → Operating system installer launches     │
│    │                                                            │
│    ▼                                                            │
│  Packages are retrieved from HTTP/NFS, and OS installation completes │
└─────────────────────────────────────────────────────────────────┘
```

---

### 2.5. Network Environment Requirements

#### 2.5.1. DHCP Configuration

The PXE boot process depends on the DHCP server to provide the following information:

| DHCP Option | Purpose | Example Value |
|-------------|---------|---------------|
| Standard DHCP | Assigns the IP address, gateway, and DNS server | 10.0.92.57/24 |
| Option 66 (Next Server) | Specifies the TFTP server IP address | 10.0.92.134 |
| Option 67 (Boot Filename) | Specifies the boot file path on the TFTP server | /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI |

#### 2.5.2. TFTP Server Directory Structure

```
/data/tftp/                              ← TFTP root directory
├── v100/ubuntu/
│   ├── EFI/BOOT/
│   │   ├── BOOTRISCV64.EFI             ← GRUB bootloader
│   │   └── grub.cfg                    ← GRUB configuration file
│   └── images/pxeboot/
│       ├── vmlinuz                      ← Linux kernel
│       └── initrd.img                   ← Initial RAM disk
└── v100/openeuler/
    └── images/pxeboot/
        ├── vmlinuz                      ← openEuler kernel
        └── initrd.img                   ← openEuler initrd
```

---

### 2.6. FAQ

**Q: After selecting PXE boot, the client reports `PXE-E16: No valid offer received`, or DHCP times out.**
- Check that the Ethernet cable is connected properly.
- Verify that the DHCP server is configured with Options 66 and 67.
- Verify that the network interface used by the V100 is on the same network segment as the DHCP service.

**Q: GRUB downloads successfully but drops to the `grub>` command line instead of displaying the menu.**
- GRUB cannot locate `grub.cfg`. Verify that the path to `grub.cfg` on the TFTP server is correct.
- Verify that the GRUB EFI file contains the TFTP network modules (the `efinet`, `net`, and `tftp` modules must be included when packaging with `grub-mkimage`).
- Run `set` at the `grub>` prompt to check the `prefix` variable and verify that `grub.cfg` is stored at the corresponding path.

**Q: The GRUB menu appears, but selecting an entry results in `File not found`.**
- The kernel or initrd file name in `grub.cfg` does not match the corresponding file name on the TFTP server.
- Check file names for case and extension mismatches (for example, `vmlinuz` versus `vmlinux`, or `initrd.img` versus `initrd`).

**Q: The system produces no output for a long time after loading the kernel.**
- A large file (~ approximately 100 MB) transferred over TFTP can take 1–3 minutes; wait for the transfer to complete.
- Verify that the console parameters in `grub.cfg` match the physical serial port (for example, `console=ttyS0,115200`).

**Q: How can I determine which network interface PXE is using?**
- Each PXE boot entry in the Boot Manager displays a **Device Path** on the right that includes the MAC address.
- The portion formatted as `MAC(xxxxxxxxxxxx,0x1)` is the MAC address of the network interface.

---

### 2.7. Notes

- PXE boot requires the Network Stack to be enabled and IPv4 PXE Support to be enabled.
- Multiple DHCP servers must not be configured on the same network segment, as this may cause PXE clients to receive incorrect boot information.
- The GRUB EFI file must include the network modules (`efinet`, `net`, and `tftp`). Otherwise, GRUB cannot use TFTP to access the configuration file and kernel after it starts.
- Before the first PXE boot, it is recommended to verify network connectivity through the UEFI Shell.


