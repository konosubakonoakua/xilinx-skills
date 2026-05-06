# PetaLinux 命令与示例参考

## 环境准备

```bash
# 安装 PetaLinux 依赖（Ubuntu 20.04/22.04）
sudo apt-get install -y \
    gawk python3 python3-pexpect python3-git python3-jinja2 \
    gcc-multilib build-essential socat cpio unzip rsync \
    diffstat texinfo chrpath autoconf automake \
    libsdl1.2-dev libglib2.0-dev libssl-dev

# 设置 PetaLinux 环境（每次新终端都需要）
source /opt/petalinux/2024.2/settings.sh
```

## 命令速查

### petalinux-create — 创建工程

```bash
# 从模板创建（最常用）
petalinux-create --type project --template zynqMP --name my_petalinux_proj

# 从 BSP 创建
petalinux-create --type project -s /path/to/xilinx-zcu104-v2024.2-final.bsp

# 创建自定义应用
petalinux-create --type apps --name my-app --enable
```

### petalinux-config — 配置

```bash
petalinux-config                              # 顶层系统配置
petalinux-config --get-hw-description=<xsa>   # 导入/更换 XSA
petalinux-config -c kernel                    # Linux 内核配置
petalinux-config -c rootfs                    # rootfs 软件包配置
petalinux-config -c u-boot                    # U-Boot 配置
```

### petalinux-build — 构建

```bash
petalinux-build                    # 完整构建（首次 30-90 分钟）
petalinux-build -c kernel          # 仅内核
petalinux-build -c u-boot          # 仅 U-Boot
petalinux-build -c rootfs          # 仅 rootfs
petalinux-build -c device-tree     # 仅设备树
petalinux-build -c <app-name>      # 仅自定义应用
petalinux-build -x distclean       # 清理所有构建缓存（不删除配置）
```

### petalinux-package — 打包

```bash
# 标准启动镜像（含 bitstream）
petalinux-package --boot \
    --fsbl   ./images/linux/zynqmp_fsbl.elf \
    --pmufw  ./images/linux/pmufw.elf \
    --atf    ./images/linux/bl31.elf \
    --fpga   ./images/linux/system.bit \
    --u-boot ./images/linux/u-boot.elf \
    --force

# 不含 bitstream（运行时动态加载）
petalinux-package --boot \
    --fsbl ./images/linux/zynqmp_fsbl.elf \
    --pmufw ./images/linux/pmufw.elf \
    --atf ./images/linux/bl31.elf \
    --u-boot ./images/linux/u-boot.elf \
    --force

# 生成 SDK sysroot（用于应用交叉编译）
petalinux-package --sysroot

# 生成 WIC 镜像（可直接 dd 到 SD 卡）
petalinux-package --wic --wic-extra-args "-c gzip"
```

### petalinux-boot — 启动/仿真

```bash
petalinux-boot --qemu --kernel          # QEMU 仿真
petalinux-boot --jtag --kernel          # JTAG 下载内核
petalinux-boot --jtag --kernel --fpga images/linux/system.bit  # JTAG 含 bitstream
```

## 构建输出文件

```
images/linux/
├── BOOT.BIN          # 启动镜像（FSBL + PMU + ATF + U-Boot + 可选 bitstream）
├── boot.scr          # U-Boot 启动脚本
├── image.ub          # FIT 镜像（内核 + 设备树），或单独：Image + system.dtb
├── rootfs.ext4       # ext4 根文件系统
├── rootfs.tar.gz     # rootfs 压缩包（手动部署用）
├── petalinux-sdimage.wic.gz  # WIC 整盘镜像
├── zynqmp_fsbl.elf   # First Stage Boot Loader
├── pmufw.elf         # PMU Firmware
├── bl31.elf          # ARM Trusted Firmware
└── u-boot.elf        # U-Boot
```

## menuconfig 常用路径速查

### 顶层配置 (petalinux-config)

| 配置项 | menuconfig 路径 |
|--------|----------------|
| u-boot config target | Subsystem AUTO Hardware Settings → u-boot Configuration |
| MACHINE_NAME | Subsystem AUTO Hardware Settings → DTG Settings |
| rootfs 类型 (INITRD/EXT4/NFS) | Image Packaging Configuration → Root filesystem type |
| 固件版本 | Firmware Version Configuration |

### 内核配置 (petalinux-config -c kernel)

| 需求 | 路径 |
|------|------|
| 以太网驱动 | Device Drivers → Network device support |
| USB 支持 | Device Drivers → USB support |
| Ext4 支持 | File systems → Ext4 journalling file system support |
| 抢占模型 (RT) | General setup → Preemption Model → Fully Preemptible |

### rootfs 配置 (petalinux-config -c rootfs)

| 包 | 路径 |
|----|------|
| busybox | Filesystem Packages → base |
| gdb | Filesystem Packages → misc |
| libstdc++ | Filesystem Packages → libs |
| 自托管 (含 gcc) | PetaLinux Package Groups → packagegroup-petalinux-self-hosted |
| OpenCV | PetaLinux Package Groups → packagegroup-petalinux-opencv |

## 设备树定制

### system-user.dtsi 完整示例

编辑：`./project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi`

```dts
/include/ "system-conf.dtsi"
/ {
    /* 自定义根节点属性 */
    model = "My Custom ZynqMP Board";
    compatible = "my-company,my-board", "xlnx,zynqmp";

    /* 自定义 GPIO */
    gpio-leds {
        compatible = "gpio-leds";
        status = "okay";
        led0 {
            label = "user-led0";
            gpios = <&gpio 78 0>;  /* MIO 78 */
            default-state = "on";
        };
    };
};

/* 启用/配置已有节点 */
&uart0 {
    status = "okay";
};

&gem3 {
    status = "okay";
    phy-mode = "rgmii-id";
    phy-handle = <&phy0>;
    mdio {
        #address-cells = <1>;
        #size-cells = <0>;
        phy0: ethernet-phy@c {
            reg = <0xc>;
        };
    };
};

/* 自定义 PL IP 节点（AXI GPIO 示例）*/
&axi_gpio_0 {
    status = "okay";
    xlnx,all-outputs = <0x1>;
    xlnx,gpio-width = <0x8>;
};
```

### 查看自动生成的设备树

```bash
cat ./components/plnx_workspace/device-tree/device-tree/pl.dtsi
cat ./components/plnx_workspace/device-tree/device-tree/system-top.dts
```

## 自定义应用程序

### my-app.c 示例

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>
#include <stdint.h>

#define MY_IP_BASE  0xA0010000  // 与 Vivado Address Editor 一致

int main(void) {
    int fd = open("/dev/mem", O_RDWR | O_SYNC);
    if (fd < 0) { perror("open /dev/mem"); return 1; }

    volatile uint32_t *ip = mmap(NULL, 0x10000,
        PROT_READ | PROT_WRITE, MAP_SHARED, fd, MY_IP_BASE);

    // 写控制寄存器（ap_start）
    ip[0] = 1;
    // 等待完成（ap_done）
    while (!(ip[1] & 0x2));
    printf("HLS IP 完成，结果：%u\n", ip[4]);

    munmap((void*)ip, 0x10000);
    close(fd);
    return 0;
}
```

### my-app.bb recipe

```bitbake
SUMMARY = "My PL control application"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://my-app.c"
S = "${WORKDIR}"

do_compile() {
    ${CC} ${CFLAGS} ${LDFLAGS} my-app.c -o my-app
}

do_install() {
    install -d ${D}${bindir}
    install -m 0755 my-app ${D}${bindir}
}
```

## SD 卡部署

### 方法 1：WIC 镜像（推荐）

```bash
gunzip ./images/linux/petalinux-sdimage.wic.gz
sudo dd if=./images/linux/petalinux-sdimage.wic of=/dev/sdX bs=4M status=progress
sync
```

### 方法 2：手动分区（两分区）

分区布局：FAT32（256MB+，放 BOOT.BIN/boot.scr/image.ub）+ EXT4（剩余，放 rootfs）

```bash
# FAT32 分区
cp images/linux/BOOT.BIN  /mnt/boot/
cp images/linux/boot.scr  /mnt/boot/
cp images/linux/image.ub  /mnt/boot/    # FIT 镜像（内核+设备树）

# EXT4 分区
sudo tar -xf images/linux/rootfs.tar.gz -C /mnt/rootfs/
```

## Linux 运行时动态加载 bitstream

```bash
# 在目标板 Linux 上
cp design.bit /lib/firmware/
echo 0 > /sys/class/fpga_manager/fpga0/flags
echo design.bit > /sys/class/fpga_manager/fpga0/firmware
cat /sys/class/fpga_manager/fpga0/state  # 应显示 "operating"
```

## 调试命令

```bash
# 查看构建日志
bitbake -e my-app | grep ^SRC_URI
cat build/tmp/work/*/my-app/*/temp/log.do_compile

# 查看内核版本
cat build/tmp/work-shared/*/kernel-source/.config | grep CONFIG_LOCALVERSION
```

## 常见问题

**Q：`petalinux-config` 报 XSA 版本不匹配**
```
原因：Vivado 和 PetaLinux 版本不一致
解决：确保两者版本完全一致（如均用 2024.2）
```

**Q：构建时 `do_compile` 报错找不到头文件**
```bash
# 检查 rootfs 中是否缺少依赖包
petalinux-config -c rootfs
# 搜索并启用所需库
```

**Q：U-Boot 无法找到 `image.ub`**
```
原因：FAT 分区文件名或 boot.scr 中的文件名不匹配
解决：检查 boot.scr 内容（执行 strings boot.scr），确认文件名一致
```

**Q：如何在 Linux 中访问自定义 PL IP？**
```
方法 1：/dev/mem + mmap（见上方应用示例）
方法 2：编写 UIO 驱动（在 DTS 中添加 compatible = "generic-uio" 节点）
方法 3：编写完整内核驱动模块
```
