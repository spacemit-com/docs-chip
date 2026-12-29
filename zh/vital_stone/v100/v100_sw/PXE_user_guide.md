---
title: PXE 用户指南
sidebar_position: 4
---

# PXE 用户指南

## 1. PXE 服务器搭建

### 1.1. 概述

介绍如何为 V100 RISC-V 服务器搭建 PXE 网络启动环境，使目标机器能够通过网络引导并安装操作系统。

PXE 环境由三个核心服务组成（TFTP / DHCP 实现方法不一，前两步仅作参考）：


| 服务 | 作用 | 端口 |
|------|------|------|
| DHCP | 分配 IP 地址，告知客户端 TFTP 服务器地址和引导文件路径 | UDP 67/68 |
| TFTP | 提供引导文件（GRUB EFI、内核、initrd） | UDP 69 |
| HTTP/NFS | 提供操作系统安装源（软件包仓库） | TCP 80 / TCP 2049 |

---

### 1.2. 环境要求

- PXE 服务器操作系统：CentOS 7/8、Ubuntu 20.04+ 或其他主流 Linux 发行版
- 网络：PXE 服务器与目标机器在同一二层网段，或 DHCP Relay 可达
- 存储空间：至少 10GB（存放 ISO、内核、initrd 等文件）
- 所需文件：
  - `BOOTRISCV64.EFI` — GRUB 引导程序（需包含 TFTP 网络模块）
  - `vmlinuz` — Linux 内核
  - `initrd.img` — 初始内存盘
  - 操作系统 ISO 或软件包仓库

---

### 1.3. 第一步：安装 TFTP 服务

TFTP 用于向 PXE 客户端提供引导文件。

#### 1.3.1. CentOS/RHEL

```bash
# 安装 tftp-server
sudo yum install -y tftp-server xinetd

# 编辑 xinetd 配置
sudo vi /etc/xinetd.d/tftp
```

配置内容：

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
# 启动服务
sudo systemctl enable xinetd
sudo systemctl restart xinetd

# 或使用 systemd socket 方式（推荐）
sudo systemctl enable tftp.socket
sudo systemctl start tftp.socket
```

如果使用 systemd socket 方式，需要修改 TFTP 根目录。创建 override 文件：

```bash
sudo systemctl edit tftp.service
```

写入以下内容将根目录改为 `/data/tftp`：

```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/in.tftpd -s /data/tftp
```

#### 1.3.2. Ubuntu/Debian

```bash
# 安装 tftpd-hpa
sudo apt update && sudo apt install -y tftpd-hpa

# 编辑配置
sudo vi /etc/default/tftpd-hpa
```

配置内容：

```ini
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/data/tftp"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

```bash
# 启动服务
sudo systemctl enable tftpd-hpa
sudo systemctl restart tftpd-hpa
```

#### 1.3.3. 创建 TFTP 根目录

```bash
sudo mkdir -p /data/tftp
sudo chmod 755 /data/tftp
```

#### 1.3.4. 验证 TFTP 服务

```bash
# 确认端口监听
sudo ss -ulnp | grep :69

# 放置测试文件
echo "tftp test" | sudo tee /data/tftp/test.txt

# 本地测试下载
sudo yum install -y tftp  # CentOS
# 或 sudo apt install -y tftp-hpa  # Ubuntu
tftp 127.0.0.1 -c get test.txt && cat test.txt
```

---

### 1.4. 第二步：配置 DHCP 服务

DHCP 服务负责为 PXE 客户端分配 IP 地址，并通过 Option 66/67 告知 TFTP 服务器地址和引导文件路径。

#### 1.4.1. 方案 A：网络设备配置（推荐）

如果网段内已有交换机/路由器提供 DHCP 服务，直接在设备上添加 PXE 相关配置即可，无需在 PXE 服务器上额外部署 DHCP。

华为/H3C 交换机示例：

```
[Switch] dhcp server ip-pool pxe-pool
[Switch-ip-pool] network 10.0.92.0 mask 255.255.255.0
[Switch-ip-pool] gateway-list 10.0.92.1
[Switch-ip-pool] next-server 10.0.92.134
[Switch-ip-pool] option 66 ip-address 10.0.92.134
[Switch-ip-pool] option 67 ascii /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI
```

Cisco IOS 示例：

```
ip dhcp pool PXE
 network 10.0.92.0 255.255.255.0
 default-router 10.0.92.1
 next-server 10.0.92.134
 bootfile /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI
```

| DHCP 选项 | 作用 | 示例值 |
|-----------|------|--------|
| Option 66 (Next Server) | TFTP 服务器 IP | 10.0.92.134 |
| Option 67 (Boot Filename) | GRUB 引导文件在 TFTP 上的路径 | /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI |

#### 1.4.2. 方案 B：dnsmasq Proxy 模式

如果无法修改现有 DHCP 服务器配置，可在 PXE 服务器上部署 dnsmasq 作为 Proxy DHCP，仅补发 PXE 引导信息，不分配 IP 地址，与现有 DHCP 不冲突。

```bash
# 安装 dnsmasq
sudo yum install -y dnsmasq   # CentOS
# 或 sudo apt install -y dnsmasq  # Ubuntu

# 创建配置文件
sudo tee /etc/dnsmasq.d/pxe-proxy.conf << 'EOF'
# 不启用 DNS 功能，避免端口冲突
port=0

# 监听的网卡（改为实际网卡名）
interface=eth0

# Proxy 模式：不分配 IP，只补发 PXE 引导信息
dhcp-range=10.0.92.0,proxy

# 引导文件路径（等同于 Option 67）
dhcp-boot=/v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI

# 启用内置 TFTP
enable-tftp
tftp-root=/data/tftp

# 调试日志
log-dhcp
EOF

# 启动服务
sudo systemctl enable dnsmasq
sudo systemctl restart dnsmasq
```

Proxy 模式工作原理：

```
PXE 客户端广播 DHCP Discover
    │
    ├─► 现有 DHCP 服务器回应：分配 IP 地址
    │
    └─► dnsmasq (Proxy) 回应：补发 TFTP 地址 + 引导文件路径
```

> **注意：** Proxy 模式要求网段内已有正常工作的 DHCP 服务器。如果网段内没有 DHCP，需要使用完整模式（将 `dhcp-range=10.0.92.0,proxy` 改为 `dhcp-range=10.0.92.200,10.0.92.250,255.255.255.0,12h`）。

#### 1.4.3. 方案 C：ISC DHCP Server（完整 DHCP）

如果网段内没有 DHCP 服务，需要在 PXE 服务器上部署完整的 DHCP 服务：

```bash
# 安装
sudo yum install -y dhcp   # CentOS
# 或 sudo apt install -y isc-dhcp-server  # Ubuntu

# 编辑配置
sudo vi /etc/dhcp/dhcpd.conf
```

配置内容：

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

> **警告：** 同一网段内不能同时存在两个分配 IP 的 DHCP 服务器，否则会导致地址冲突。部署前务必确认网段内没有其他 DHCP 服务。

---

### 1.5. 第三步：准备 GRUB 引导文件

GRUB 是 PXE 启动链中的关键环节。V100 使用 RISC-V 架构，需要 `riscv64-efi` 格式的 GRUB。

#### 1.5.1. 关键要求

GRUB EFI 文件**必须包含 TFTP 网络模块**。如果缺少网络模块，GRUB 启动后无法通过 TFTP 读取 `grub.cfg` 和内核文件，会直接掉到 `grub>` 命令行。

#### 1.5.2. 从发行版 ISO 提取

大部分发行版 ISO 中自带 `BOOTRISCV64.EFI`，可直接使用：

```bash
# 挂载 ISO
sudo mkdir -p /mnt/iso
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /mnt/iso

# 提取 GRUB EFI
cp /mnt/iso/EFI/BOOT/BOOTRISCV64.EFI /data/tftp/v100/ubuntu/EFI/BOOT/

sudo umount /mnt/iso
```

> **提示：** 不同发行版的 GRUB 编译配置不同。如果提取的 GRUB 启动后无法访问 TFTP（报 `disk 'tftp,...' not found`），说明该 GRUB 未包含网络模块，需要手动打包。

#### 1.5.3. 手动打包 GRUB（包含网络模块）

当发行版自带的 GRUB 缺少网络模块时，需要使用 `grub-mkimage` 重新打包：

```bash
# 在 RISC-V 环境中安装 grub 工具
sudo apt install grub-efi-riscv64-bin   # Ubuntu/Debian

# 打包 GRUB EFI，将关键模块编译进核心镜像
grub-mkimage -O riscv64-efi \
    -o /data/tftp/v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI \
    -p /EFI/BOOT \
    efinet net tftp boot linux normal configfile \
    serial terminal echo test ls cat part_gpt part_msdos fat ext2 search
```

参数说明：

| 参数 | 说明 |
|------|------|
| `-O riscv64-efi` | 输出格式为 RISC-V 64 位 EFI |
| `-o <path>` | 输出文件路径 |
| `-p /EFI/BOOT` | prefix 路径，GRUB 启动后在此路径下查找 grub.cfg |
| 模块列表 | `efinet net tftp` 为网络必需模块 |

#### 1.5.4. 验证 GRUB 网络模块

PXE 启动进入 `grub>` 命令行后，执行以下命令验证：

```
grub> insmod efinet
grub> insmod net
grub> insmod tftp
```

- 无报错 → 模块可用，执行 `net_bootp` 获取网络后即可访问 TFTP
- 报 `error: file not found` → 模块未内置，需要重新打包 GRUB

---

### 1.6. 第四步：配置 grub.cfg

`grub.cfg` 是 GRUB 的配置文件，定义启动菜单和内核加载参数。

#### 1.6.1. 确定 grub.cfg 存放路径

GRUB 根据编译时的 `prefix` 参数决定去哪里找 `grub.cfg`。可在 `grub>` 命令行中执行 `set` 查看 `prefix` 变量：

```
grub> set
prefix='(tftp,10.0.92.134)/EFI/BOOT'
```

上例表示 GRUB 会在 TFTP 的 `/EFI/BOOT/grub.cfg` 路径查找配置文件，对应服务器上的 `/data/tftp/EFI/BOOT/grub.cfg`。

#### 1.6.2. grub.cfg 示例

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

关键参数说明：

| 参数 | 说明 |
|------|------|
| `serial --speed=115200` | 启用串口输出，波特率 115200 |
| `terminal_input/output` | 同时支持 console 和 serial 输出 |
| `ip=dhcp` | 内核启动后通过 DHCP 获取网络配置 |
| `console=ttyS0,115200` | 内核日志输出到串口 |
| `earlycon=sbi` | RISC-V 早期控制台，通过 SBI 输出 |
| `inst.repo=` | openEuler/RHEL 系安装源地址 |
| `url=` | Ubuntu Live Server ISO 下载地址 |

> **重要：** `grub.cfg` 中的内核和 initrd 文件名必须与 TFTP 服务器上的实际文件名完全一致（区分大小写）。

---

### 1.7. 第五步：准备内核和 initrd

从操作系统 ISO 中提取内核和 initrd 文件，放置到 TFTP 目录：

```bash
# 创建目录结构
mkdir -p /data/tftp/v100/ubuntu/EFI/BOOT
mkdir -p /data/tftp/v100/ubuntu/images/pxeboot
mkdir -p /data/tftp/v100/openeuler/images/pxeboot

# 从 Ubuntu ISO 提取
sudo mount -o loop ubuntu-26.04-live-server-riscv64.iso /mnt/iso
cp /mnt/iso/casper/vmlinuz /data/tftp/v100/ubuntu/images/pxeboot/
cp /mnt/iso/casper/initrd /data/tftp/v100/ubuntu/images/pxeboot/initrd.img
sudo umount /mnt/iso

# 从 openEuler ISO 提取
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /mnt/iso
cp /mnt/iso/images/pxeboot/vmlinuz /data/tftp/v100/openeuler/images/pxeboot/
cp /mnt/iso/images/pxeboot/initrd.img /data/tftp/v100/openeuler/images/pxeboot/
sudo umount /mnt/iso
```

#### 1.7.1. 最终目录结构

```
/data/tftp/
├── v100/
│   ├── ubuntu/
│   │   ├── EFI/BOOT/
│   │   │   ├── BOOTRISCV64.EFI        ← GRUB 引导程序（含网络模块）
│   │   │   └── grub.cfg               ← GRUB 配置文件
│   │   └── images/pxeboot/
│   │       ├── vmlinuz                 ← Ubuntu 内核
│   │       └── initrd.img              ← Ubuntu initrd
│   └── openeuler/
│       └── images/pxeboot/
│           ├── vmlinuz                 ← openEuler 内核
│           └── initrd.img              ← openEuler initrd
```

---

### 1.8. 第六步：配置安装源（HTTP/NFS）

内核启动后，操作系统安装程序需要从网络获取软件包。常用方式有 HTTP 和 NFS 两种。

#### 1.8.1. 方式 A：HTTP 安装源

```bash
# 安装 HTTP 服务器
sudo yum install -y httpd    # CentOS
# 或 sudo apt install -y apache2  # Ubuntu

# 挂载 ISO 到 HTTP 目录
sudo mkdir -p /var/www/html/openeuler
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /var/www/html/openeuler

# 启动 HTTP 服务
sudo systemctl enable httpd
sudo systemctl restart httpd
```

grub.cfg 中对应的内核参数：

```
# openEuler
inst.repo=http://10.0.92.134/openeuler/

# Ubuntu (直接下载 ISO)
url=http://10.0.92.134/ubuntu-26.04-live-server-riscv64.iso
```

#### 1.8.2. 方式 B：NFS 安装源

NFS 适合局域网环境，传输效率高于 HTTP 下载整个 ISO。

```bash
# 安装 NFS 服务
sudo yum install -y nfs-utils   # CentOS
# 或 sudo apt install -y nfs-kernel-server  # Ubuntu

# 挂载 ISO
sudo mkdir -p /data/nfs/v100/openeuler
sudo mount -o loop openEuler-24.03-LTS-SP3-RVA23-riscv64-dvd.iso /data/nfs/v100/openeuler

# 配置 NFS 导出
echo "/data/nfs/v100/openeuler *(ro,sync,no_root_squash)" | sudo tee -a /etc/exports

# 生效并启动
sudo exportfs -ra
sudo systemctl enable nfs-server
sudo systemctl restart nfs-server
```

grub.cfg 中对应的内核参数：

```
# openEuler NFS 安装源
inst.repo=nfs:10.0.92.134:/data/nfs/v100/openeuler/
```

#### 1.8.3. 验证安装源

```bash
# 验证 HTTP
curl -I http://10.0.92.134/openeuler/.treeinfo

# 验证 NFS
showmount -e 10.0.92.134
```

---

### 1.9. 防火墙配置

确保 PXE 相关端口未被防火墙阻挡：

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

或临时关闭防火墙进行测试：

```bash
sudo systemctl stop firewalld   # CentOS
sudo ufw disable                # Ubuntu
```

---

### 1.10. 故障排查

#### 1.10.1. DHCP 阶段失败

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| PXE 客户端超时无响应 | DHCP 服务未运行或网络不通 | `sudo systemctl status dhcpd` / 检查网线 |
| 获取 IP 但无 PXE 信息 | Option 66/67 未配置 | 检查 DHCP 配置中的 next-server 和 filename |
| 获取到错误的引导文件路径 | Option 67 路径拼写错误 | 核对 TFTP 目录中的实际文件路径 |

#### 1.10.2. TFTP 阶段失败

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| 下载引导文件失败 | TFTP 服务未运行或路径错误 | `ss -ulnp \| grep :69`，检查文件是否存在 |
| 文件大小为 0 | 文件权限问题 | `chmod 644` 确保 TFTP 用户可读 |

#### 1.10.3. GRUB 阶段失败

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| 掉到 `grub>` 命令行 | grub.cfg 路径不对或 GRUB 无法访问 TFTP | `set` 查看 prefix，确认 grub.cfg 位置 |
| `disk 'tftp,...' not found` | GRUB 缺少网络模块 | 需要用 `grub-mkimage` 重新打包 |
| `File not found` | grub.cfg 中文件名与实际不一致 | 核对 TFTP 目录中的文件名（区分大小写） |

#### 1.10.4. 内核加载阶段失败

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| 选择菜单项后长时间无输出 | TFTP 传输大文件中（正常） | 等待 1-3 分钟 |
| 内核 panic | initrd 与内核版本不匹配 | 确保 vmlinuz 和 initrd 来自同一 ISO |
| 无串口输出 | console 参数错误 | 确认 `console=ttyS0,115200` 与实际串口一致 |

#### 1.10.5. 通用调试命令

```bash
# 查看 TFTP 传输日志
sudo journalctl -u tftp -f
# 或
tail -f /var/log/messages | grep tftp

# 查看 DHCP 日志
sudo journalctl -u dhcpd -f
# 或 dnsmasq 日志
sudo journalctl -u dnsmasq -f

# 抓包分析 PXE 流程
sudo tcpdump -i eth0 -n port 67 or port 68 or port 69 -vv
```

---

## 2. PXE 网络启动

### 2.1. 功能简介

PXE（Preboot Execution Environment）网络启动允许 V100 服务器通过网络引导操作系统安装程序，无需本地安装介质（U 盘、光盘）。适用于批量部署、无盘启动和远程装机场景。

---

### 2.2. 使用前准备

1. 确保 V100 服务器至少有一个网口通过网线连接到已配置 PXE 服务的网段。
2. 网段内需要部署以下服务（通常由 IT 管理员预先配置）：
   - **DHCP 服务器** — 分配 IP 地址并提供 PXE 引导信息（Option 66/67）
   - **TFTP 服务器** — 提供引导文件（GRUB EFI、内核、initrd）
   - **安装源**（HTTP/NFS）— 提供操作系统安装包
3. 确认目标网口的 MAC 地址（可在 BIOS Setup 的 Boot Manager 中查看）。

---

### 2.3. 操作步骤

#### 2.3.1. 第一步：进入 BIOS Setup

开机时按下 `Del` 或 `F2` 进入 BIOS Setup 界面：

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

#### 2.3.2. 第二步：确认网络栈配置

进入 **Network Stack Configuration**，确保以下选项正确（根据实际网络环境选择）：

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

| 选项 | 推荐值 | 说明 |
|------|--------|------|
| Network Stack | Enabled | 启用 UEFI 网络协议栈，PXE 启动的前提 |
| IPv4 PXE Support | Enabled | 启用 IPv4 PXE 引导支持 |
| IPv6 PXE Support | Disabled | 除非网络环境需要 IPv6，否则保持关闭 |
| IPv4 HTTP Support | Disabled | HTTP Boot 功能，与 PXE 无关，按需开启 |
| IPv6 HTTP Support | Disabled | 同上 |

> **重要：**修改配置后按 `F10` 保存并退出，设置才会生效。

#### 2.3.3. 第三步：选择 PXE 启动

返回主菜单，进入 **Boot Manager**，选择对应网口的 PXE 启动项：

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

选择 **UEFI PXEv4 (MAC:xxxxxxxxxxxx)** 项，按 `Enter` 开始 PXE 网络启动。

> 右侧 **Device Path** 显示了该启动项对应的网口 MAC 地址，可据此确认使用的是哪个网口。

#### 2.3.4. 第四步：等待 DHCP 和文件下载

选择 PXE 启动后，系统将自动完成以下流程：

1. **DHCP 阶段** — 通过 DHCP 协议（Discover → Offer → Request → Ack）获取 IP 地址，同时从 DHCP 服务器获取 TFTP 服务器地址（Option 66）和引导文件路径（Option 67）。
2. **TFTP 下载阶段** — 根据 DHCP 提供的信息，从 TFTP 服务器下载 GRUB 引导程序（`BOOTRISCV64.EFI`）。
3. **GRUB 启动** — 下载完成后自动执行 GRUB，GRUB 再从 TFTP 加载配置文件（`grub.cfg`）。

此过程通常在数秒内完成。如果长时间无响应，请检查网络连接和 DHCP/TFTP 服务是否正常。

#### 2.3.5. 第五步：选择安装系统

下载完成后，GRUB 引导菜单将自动显示：

```
GNU GRUB  version 2.14

   Install openEuler 24.03-LTS-SP3 RVA23
   Install Ubuntu 26.04 RISCV64



   Use the ↑ and ↓ keys to select which entry is highlighted.
   Press enter to boot the selected OS.
```

使用方向键选择目标系统，按 `Enter` 确认。GRUB 将通过 TFTP 下载内核和 initrd 文件，随后进入操作系统安装程序。

> 内核和 initrd 文件较大（约 100MB），TFTP 传输可能需要 1-3 分钟，期间无进度显示属于正常现象。

---

### 2.4. PXE 启动流程总览

```
┌─────────────────────────────────────────────────────────────────┐
│  V100 上电                                                       │
│    │                                                             │
│    ▼                                                             │
│  UEFI 固件初始化                                                  │
│    │                                                             │
│    ▼                                                             │
│  Boot Manager → 选择 UEFI PXEv4                                  │
│    │                                                             │
│    ▼                                                             │
│  DHCP 获取 IP + TFTP 服务器地址 + 引导文件路径                      │
│    │                                                             │
│    ▼                                                             │
│  TFTP 下载 BOOTRISCV64.EFI (GRUB)                                │
│    │                                                             │
│    ▼                                                             │
│  GRUB 加载 grub.cfg → 显示启动菜单                                │
│    │                                                             │
│    ▼                                                             │
│  TFTP 下载 vmlinuz + initrd.img                                  │
│    │                                                             │
│    ▼                                                             │
│  Linux 内核启动 → 进入操作系统安装程序                              │
│    │                                                             │
│    ▼                                                             │
│  从 HTTP/NFS 安装源获取软件包，完成系统安装                         │
└─────────────────────────────────────────────────────────────────┘
```

---

### 2.5. 网络环境要求

#### 2.5.1. DHCP 配置

PXE 启动依赖 DHCP 服务器提供以下信息：

| DHCP 选项 | 作用 | 示例值 |
|-----------|------|--------|
| 标准 DHCP | 分配 IP 地址、网关、DNS | 10.0.92.57/24 |
| Option 66 (Next Server) | TFTP 服务器 IP 地址 | 10.0.92.134 |
| Option 67 (Boot Filename) | 引导文件在 TFTP 上的路径 | /v100/ubuntu/EFI/BOOT/BOOTRISCV64.EFI |

#### 2.5.2. TFTP 服务器目录结构

```
/data/tftp/                              ← TFTP 根目录
├── v100/ubuntu/
│   ├── EFI/BOOT/
│   │   ├── BOOTRISCV64.EFI             ← GRUB 引导程序
│   │   └── grub.cfg                    ← GRUB 配置文件
│   └── images/pxeboot/
│       ├── vmlinuz                      ← Linux 内核
│       └── initrd.img                   ← 初始内存盘
└── v100/openeuler/
    └── images/pxeboot/
        ├── vmlinuz                      ← openEuler 内核
        └── initrd.img                   ← openEuler initrd
```

---

### 2.6. 常见问题

**Q：选择 PXE 启动后提示 "PXE-E16: No valid offer received" 或 DHCP 超时？**
- 检查网线是否连接正常
- 确认 DHCP 服务器已配置 Option 66/67
- 确认 V100 使用的网口与 DHCP 服务在同一网段

**Q：GRUB 下载成功但掉到 `grub>` 命令行，没有出现菜单？**
- GRUB 找不到 `grub.cfg`，检查 TFTP 服务器上 grub.cfg 的路径是否正确
- 确认 GRUB EFI 文件包含 TFTP 网络模块（使用 `grub-mkimage` 打包时需包含 `efinet net tftp` 模块）
- 在 `grub>` 中执行 `set` 查看 `prefix` 变量，确认 grub.cfg 放在对应路径

**Q：GRUB 菜单出现但选择后报 `File not found`？**
- `grub.cfg` 中的内核/initrd 文件名与 TFTP 服务器上的实际文件名不一致
- 检查大小写和扩展名（如 `vmlinuz` vs `vmlinux`，`initrd.img` vs `initrd`）

**Q：内核加载后长时间无输出？**
- TFTP 传输大文件（~ 100MB）需要 1-3 分钟，请耐心等待
- 确认 grub.cfg 中的 console 参数与实际串口一致（如 `console=ttyS0,115200`）

**Q：如何确认 PXE 使用的是哪个网口？**
- Boot Manager 中每个 PXE 启动项右侧显示 Device Path，包含 MAC 地址
- 格式为 `MAC(xxxxxxxxxxxx,0x1)` 的部分即为该网口的 MAC 地址

---

### 2.7. 注意事项

- PXE 启动要求 Network Stack 处于 Enabled 状态，且 IPv4 PXE Support 已开启。
- 同一网段内不应存在多个 DHCP 服务器，否则可能导致 PXE 客户端获取到错误的引导信息。
- GRUB EFI 文件必须包含网络模块（`efinet`、`net`、`tftp`），否则 GRUB 启动后无法通过 TFTP 读取配置文件和内核。
- 首次 PXE 启动前建议先通过 UEFI Shell 验证网络连通性。





