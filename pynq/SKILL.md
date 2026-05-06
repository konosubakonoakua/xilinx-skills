---
name: pynq
description: 当用户想要为自己定制的开发板或者已经存在的开发板创建PYNQ工程，编译生成PYNQ镜像时使用此技能。当用户需要在已经运行PYNQ镜像的板卡上编写/调试代码时使用此技能.
---

# PYNQ 开发指南

## 概述

此技能包含了如何定制化生成自己的PYNQ镜像，以及如何在PYNQ镜像的基础上进一步开发PYNQ代码。

## 关键规则

1. 除非用户明确要求运行PYNQ相关的python代码，否则不要自作主张运行。
2. 一定要询问或者检测会话时用户的SHELL环境：PWSH/CMD/BASH
3. 需要询问用户当前是在PYNQ镜像中还是其他环境，如果是在PYNQ镜像中则可以为用户提供运行PYNQ python代码等服务
4. PYNQ镜像中pynq-venv才是包含了完整pynq框架的python环境，通过`/usr/local/share/pynq-venv/`
5. 参考文档按需加载，不要读暂时没用到的文件

## Overlays (中文里面可以叫做覆盖层/叠加层)

覆盖层（或称硬件库）是可编程/可配置的FPGA设计，它将用户应用从Zynq处理系统扩展至可编程逻辑部分。覆盖层可用于加速软件应用程序，或针对特定应用定制硬件平台。 PYNQ覆盖层由硬件设计师创建，并通过PYNQ Python API进行封装。随后，软件开发人员可以利用Python接口对专用硬件覆盖层进行编程和控制，而无需自行设计覆盖层。

### 加载Overlays

默认情况下，系统启动时会下载一个名为base的覆盖层（比特流）到可编程逻辑单元(PL)中。这个基础覆盖层可视为开发板的参考设计。用户可以安装新覆盖层或将其复制到开发板，并在系统运行时加载到PL中。

覆盖层通常包含：
• 用于配置FPGA结构的比特流文件
• 定义可用IP核的Vivado设计HWH文件
• 将IP核作为属性暴露的Python API接口

通过PYNQ Overlay类可加载覆盖层。只需指定比特流文件名即可实例化覆盖层，该操作默认会自动下载比特流并解析HWH文件。

PYNQ Overlay类可用于加载覆盖层。通过指定比特流文件的名称来实例化覆盖层。默认情况下，实例化Overlay还会下载比特流并解析HWH文件。

```python
from pynq import Overlay
overlay = Overlay("base.bit")
```

对于基础覆盖层，我们可以使用现有的BaseOverlay类；该类将比特流中可用的IP作为该类的属性公开。

```python
from pynq.overlays.base import BaseOverlay
base_overlay = BaseOverlay("base.bit")
```

一旦实例化了覆盖层，就可以使用`help()`方法来了解覆盖层的内容。帮助信息可用于与覆盖层进行交互。请注意，如果您在自己的开发板上尝试以下代码，根据您使用的PYNQ版本和开发板型号，可能会看到不同的结果。

```python
help(base_overlay)
```

### 自定义板卡（把官方仓库作为一个submodule）

生成.bit & .hwh文件有两种方式：

1. 在Makefile中通过tcl文件重新构建vivado工程并最终导出bit & hwh
2. 用户提供自己的xsa文件，Makefile仅负责

```txt
<your repo>/
├── pynq/                           # PYNQ 官方仓库 (建议作为 submodule 引入)
│   └─ boards/<board>/base/         # PYNQ 官方base包
│   └── ...
└── Makefile                        # 自定义构建脚本（可以参考skill目录下的同名文件）
└── <patches>/                      # 给pynq官方库打的补丁
└── <scripts>/                      # 脚本工具
│   └─ yoctoenv.sh/                 # 激活pynq/sdbuild/yocto环境（可以参考scripts/目录下的同名文件）
│   └─ flashsd.sh/                  # sd卡烧写工具（可以参考scripts/目录下的同名文件）
│   └─ imgshell.sh/                 # PYNQ img文件挂载编辑工具（可以参考scripts/目录下的同名文件）
│   └─ pkgverify.sh/                # 测试指定packages是否正常工作（可以参考scripts/目录下的同名文件）
│   └─ .pkgverify.env/              # 指定packages测试环境变量（可以参考scripts/目录下的同名文件）
└── <ip>/                           # 公用ip
└── <sw_repo>/                      # 公用sw
└── <your board name 2>/            # 另一个自定义板卡根目录
└── <your board name>/              # 自定义板卡根目录
    ├── base/                       # Base Overlay 硬件抽象层
    │   ├── notebooks/              # Base Overlay 对应的 Jupyter 演示
    │   ├── __init__.py             # Python 包初始化
    │   ├── base.py                 # 定义 BaseOverlay 类 (继承 pynq.Overlay)
    │   ├── Makefile                # 构建脚本: 调用 Vivado 生成 .bit 和 .hwh
    │   └── <other files>           # RTL 源码 (.v/.sv), IP 配置, XDC 约束等
    │
    ├── notebooks/                  # 高级应用 Notebook (非 Base)
    │   └── ...
    │
    ├── packages/                   # 系统级软件包 (由 .spec 控制加载)
    │   └── demo/
    │       ├── pre.sh              # 构建前钩子: 安装依赖/下载资源
    │       ├── qemu.sh             # QEMU 仿真启动脚本
    │       └── post.sh             # 构建后钩子: 清理/打包
    │
    ├── petalinux_bsp/              # PetaLinux BSP 定制层
    │   └── meta-user/              # Yocto 的 meta-user 层
    │       ├── conf/
    │       │   └── petalinuxbsp.conf   # BSP 全局配置 (机器类型, 版本, boot 方式)
    │       │
    │       ├── recipe-bsp/         # BSP 相关配方
    │       │   ├── device-tree/
    │       │   │   └── files/
    │       │   │       └── system-user.dtsi   # 用户设备树叠加 (关键)
    │       │   │
    │       │   ├── fsbl/
    │       │   │   ├── files/xxx.patch
    │       │   │   └── fsbl-firmware_%.bbappend
    │       │   │
    │       │   └── u-boot/
    │       │       ├── files/xxx.patch
    │       │       └── u-boot-xlnx_%.bbappend
    │       │
    │       └── recipe-kernel/      # 内核相关配方
    │           └── linux/
    │               ├── linux-xlnx/
    │               │   ├── xxx.cfg       # 内核配置片段 (e.g., 开启 UIO, SPI)
    │               │   └── xxx.patch     # 内核源码补丁
    │               │
    │               ├── linux-xlnx_%.bbappend
    │               └── kernel-devsrc.bbappend   # 提供内核头文件 (用于 out-of-tree 驱动编译)
    │
    └── <your board name>.spec      # 板卡构建规格文件 (核心入口)
        # 示例: Pynq-IMPCAS-ZU15 的配置
        # ------------------------------------------------------------
        # ARCH_<BOARD> := 目标架构 (aarch64 / arm)
        # BSP_<BOARD>  := BSP 文件 (留空则使用默认 PetaLinux构建新的bsp)
        # BITSTREAM_<BOARD> := 默认加载的比特流路径 (相对于 base/)
        # FPGA_MANAGER_<BOARD> := 是否启用 FPGA Manager (1: 启用, 0: 禁用)
        # STAGE4_PACKAGES_<BOARD> := RootFS 阶段要安装的软件包列表
        # ------------------------------------------------------------
        #
        # ARCH_Pynq-IMPCAS-ZU15 := aarch64
        # BSP_Pynq-IMPCAS-ZU15 :=
        # BITSTREAM_Pynq-IMPCAS-ZU15 := base/base.bit
        # FPGA_MANAGER_Pynq-IMPCAS-ZU15 := 1
        #
        # STAGE4_PACKAGES_Pynq-IMPCAS-ZU15 := helper proxy bashrc uenv vimrc
        # STAGE4_PACKAGES_Pynq-IMPCAS-ZU15 += pynq xrt
```

## Overlay Design

覆盖层由两个主要部分组成：PL设计（比特流）和项目HWH文件。覆盖设计是硬件工程师的专业任务。本节假设读者具备数字设计、构建Zynq系统以及使用Vivado设计工具的经验。

### PL 设计

使用Xilinx® Vivado软件创建Zynq设计时，将生成一个比特流或二进制文件（.bit文件），用于编程Zynq PL
建议硬件设计师在PYNQ覆盖层中使用的IP支持可编程性。创建IP后，PL设计与任何其他Zynq设计流程相同。覆盖层中可由PYNQ控制的IP将通过内存映射连接到GPIO，也可能具有与PL的主连接。PYNQ提供Python库以与PL设计交互，可用于创建自定义驱动程序。覆盖层的Python API将在后续章节介绍。

### HWH 文件

HWH（硬件交接）文件由Vivado IP Integrator模块设计自动生成，PYNQ通过该文件自动识别Zynq系统配置，包括IP版本、中断、复位和其他控制信号。基于此信息，PYNQ可自动修改部分系统配置、分配驱动程序、启用或禁用功能，并将信号连接到对应的Python方法。

HWH文件在生成比特流时由Vivado自动生成，必须与比特流文件一同作为覆盖层的一部分提供。PYNQ的PL类会自动解析HWH文件。  
HWH文件位于以下目录：  
`<prj>.gen/sources_1/bd/<bd_name>/hw_handoff/<bd_name>.hwh`

HWH文件名需与.bit文件名匹配，例如`my_overlay.bit`和`my_overlay.hwh`。  
HWH文件在覆盖层实例化并下载时解析：

```python
from pynq import Overlay
ol = Overlay("base.bit")  # 此处解析HWH
```

若下载覆盖层时缺少HWH文件，或文件名不匹配，将显示错误。

### 可编程性

覆盖层应具备比特流后可编程性以支持系统定制。PYNQ提供多种可重用IP模块支持此功能，例如用于Pmod和Arduino接口的PYNQ MicroBlaze。不同覆盖层的IP可复用以实现运行时配置。

### Zynq PS设置

Zynq设计的Vivado项目包含两部分：PL设计和PS配置设置
建议将Zynq PS置于IP Integrator顶层，虽支持层级嵌套但不推荐。

PYNQ镜像在启动板卡时配置Zynq PS，包括DRAM设置及启用PYNQ所需的PS外设（如SD卡、以太网、USB和UART）。  
PS配置还包含系统时钟设置（包括PL时钟）。PL时钟可在运行时编程以满足覆盖层需求，此过程由PYNQ Overlay类自动管理。

下载新覆盖层时，时钟配置将从HWH文件中解析，并在下载前自动应用新设置。

### 现有Overlay

现有覆盖层可作为新设计的起点。基础覆盖层位于PYNQ仓库的板卡目录中，包含板载外设的参考IP：  
`<PYNQ repository>/boards/<board>/base`

每个文件夹中的Makefile可用于重建Vivado项目并生成覆盖层的比特流和HWH（Windows用户可直接在Vivado中运行Tcl脚本）。  
比特流和HWH文件可从板卡或GitHub仓库获取：
`<PYNQ repository>/boards/<board>/base`

## xsa overlay 工作流
1. 硬件工程师导出xsa文件
2. 软件工程师在运行pynq的办卡上执行load overlay，成功后可以下一步
3. 通过ip_dict可以查看overlay中包含的ip
4. 调用pynq api实现功能

## 文件内容举例

`__init__.py`的内容举例：

```py
__author__ = "Rafael.Ren"
__copyright__ = "Copyright 2025, IMPCAS"
__email__ = "rafael.ren@foxmail.com"

from .base import BaseOverlay
```

`base.py`的内容举例：

```py
import pynq
import os
class BaseOverlay(pynq.Overlay):
    """Custom base overlay integrating hierarchy logic and custom drivers for IMPCAS Beam Loss Monitor (ZU15)."""

    def __init__(self, bitfile, **kwargs):
        super().__init__(bitfile, **kwargs)
```

## scripts 帮助文档

### flashsd.sh

```
❯ ./flashsd.sh -h
Usage: sudo ./flashsd.sh [-n|--dry-run] <image_path> <device_node> [bs_size]
Example: sudo ./flashsd.sh --dry-run ./pynq.img /dev/sdb 16 (where 16 means 16M)
```

### imgshell.sh

```
PYNQ-IMPCAS-ZUX/scripts on  zu9 [$!] 
❯ sudo -E ./imgshell.sh -h
[sudo] password for pynq: 
Usage:
  imgshell.sh [options] <image> [selector]

Description:
  Mount partition(s) from a disk image for modification or exploration.

Options:
  -h, --help         Show this help and exit
  --explore          EXPLORE MODE: Mount ALL partitions and open in GUI explorer.
                     (In this mode, 'selector' is ignored)
  --chroot           CHROOT MODE: Enter chroot (Requires selector=root)
  --ro               Mount read-only
  --backup           Create backup before mounting
  --no-shell         Mount and wait without opening a shell
  --dry-run          Only show what would be mounted

Selector (Required unless using --explore):
  boot               First FAT/vfat partition
  root               First ext* partition
  pN                 Partition number (e.g. p1, p2)
  label=LABEL        Filesystem label
  uuid=UUID          Filesystem UUID

Examples:
  sudo imgshell.sh --explore pynq.img
  sudo imgshell.sh --chroot pynq.img root
  sudo imgshell.sh pynq.img boot
```

### pkgverify.sh

```
❯ ./pkgverify.sh -h
Usage:
  ./pkgverify.sh [options]

Core options:
  --packages-dir <dir>     Packages directory to verify
                           default: ../Pynq-IMPCAS-ZU15/packages

  --rootfs-tar <path>      Rootfs tar.gz path (aarch64 Ubuntu22)
                           default: ../pynq/sdbuild/prebuilt/pynq_rootfs.aarch64.tar.gz

  --pkgs <...>             Only verify selected packages
                           Supports:
                             --pkgs p1 p2 p3
                             --pkgs p1,p2,p3
                           Default: verify all packages in packages-dir

Mode options:
  --mode <clean|reuse>     clean: fresh rootfs each run (default)
                           reuse: reuse rootfs under --workdir (fast, stateful)

  --reset-rootfs           In reuse mode, wipe+re-extract rootfs from --rootfs-tar
                           Keeps workdir/logs but rootfs becomes clean.

  --workdir <dir>          Work directory
                           - clean mode: optional
                           - reuse mode: REQUIRED

  --keep-workdir           Do not delete workdir at end (clean mode only)
  --no-cleanup             Do not remove /tmp/pkg_verify copied files in rootfs

PYNQ env injection:
  --board <name>           PYNQ_BOARD (default: Pynq-IMPCAS-ZU15)
  --python <bin>           PYNQ_PYTHON (default: python3.10)
  --jupyter <path>         PYNQ_JUPYTER_NOTEBOOKS (default: /home/xilinx/jupyter_notebooks)
  --pynq-version <ver>     PYNQ_VERSION (default: 3.1.2)
  --proxy <url>            PYNQ_PROXY_URL (default: empty)

Interactive debugging:
  --enter-chroot           Prepare rootfs and enter interactive aarch64 chroot shell; do not run packages
  --enter-on-fail[=stage]  Enter interactive chroot shell when a step fails.
                           stage: any | pre | qemu | post (default: any)
  --continue-on-fail       Do not stop at first failure; continue remaining packages.
                           (Still returns non-zero if any failure occurred.)

Utility:
  --list                   List all packages and exit
  --status                 Show workdir/rootfs status and exit (requires --workdir)

  -h, --help               Show help

Examples:
  # Clean verify all packages (fresh rootfs each time)
  ./pkgverify.sh

  # Reuse workdir but reset rootfs to clean state (keeps logs)
  ./pkgverify.sh --mode reuse --workdir /tmp/pynq_verify --reset-rootfs --pkgs helper apt

  # Enter chroot directly
  ./pkgverify.sh --mode reuse --workdir /tmp/pynq_verify --reset-rootfs --enter-chroot

  # Enter chroot only when qemu.sh fails
  ./pkgverify.sh --mode reuse --workdir /tmp/pynq_verify --reset-rootfs --enter-on-fail=qemu --pkgs pwndbg
```

### yoctoenv.sh

```
Usage: source scripts/yoctoenv.sh
```

## 参考文件(注意一定按需加载)

- references/appendix/assign_a_static_ip.rst
- references/appendix/glossary.rst
- references/appendix/references.rst
- references/appendix/sdcard.rst
- references/appendix/technology_backgrounder.rst
- references/appendix/verification.rst

- references/getting_started/alveo_getting_started.rst
- references/getting_started/jupyter_notebooks.ipynb
- references/getting_started/jupyter_notebooks_advanced_features.ipynb
- references/getting_started/network_connection.rst
- references/getting_started/other_boards.rst
- references/getting_started/pynq_alveo.rst
- references/getting_started/pynq_sdcard_getting_started.rst
- references/getting_started/pynq_z1_setup.rst
- references/getting_started/pynq_z2_setup.rst
- references/getting_started/python_environment.ipynb
- references/getting_started/terminal.rst
- references/getting_started/zcu104_setup.rst

- references/overlay_design_methodology/board_settings.rst #
- references/overlay_design_methodology/overlay_design.rst #
- references/overlay_design_methodology/overlay_tutorial.ipynb #
- references/overlay_design_methodology/partial_reconfiguration.rst #
- references/overlay_design_methodology/pspl_interface.rst #
- references/overlay_design_methodology/pynq_and_asyncio.rst #
- references/overlay_design_methodology/pynq_microblaze_subsystem.rst #
- references/overlay_design_methodology/pynq_utils.rst #
- references/overlay_design_methodology/python-c_integration.rst #
- references/overlay_design_methodology/python_overlay_api.rst #
- references/overlay_design_methodology/python_packaging.rst #

- references/pynq_libraries/allocate.rst
- references/pynq_libraries/arduino.rst
- references/pynq_libraries/audio.rst
- references/pynq_libraries/axigpio.rst
- references/pynq_libraries/axiiic.rst
- references/pynq_libraries/debugbridge.rst
- references/pynq_libraries/dma.rst
- references/pynq_libraries/grove.rst
- references/pynq_libraries/interrupt.rst
- references/pynq_libraries/logictools.rst
- references/pynq_libraries/mmio.rst
- references/pynq_libraries/overlay.rst
- references/pynq_libraries/pl.rst
- references/pynq_libraries/pmbus.rst
- references/pynq_libraries/pmod.rst
- references/pynq_libraries/psgpio.rst
- references/pynq_libraries/pynq_microblaze_subsystem.rst
- references/pynq_libraries/pynqmb_python.rst
- references/pynq_libraries/pynqmb_reference.rst
- references/pynq_libraries/rpi.rst
- references/pynq_libraries/video.rst


- references/pynq_overlays/pynqz1/
- references/pynq_overlays/pynqz2/
- references/pynq_overlays/zcu104/
- references/pynq_overlays/loading_an_overlay.ipynb
- references/pynq_overlays/pynqz1.rst
- references/pynq_overlays/pynqz2.rst
- references/pynq_overlays/zcu104.rst

- references/pynq_packages/pynq.lib/
- references/pynq_packages/pynq.metadata/
- references/pynq_packages/pynq.pl_server/
- references/pynq_packages/pynq.bitstream.rst
- references/pynq_packages/pynq.buffer.rst
- references/pynq_packages/pynq.devicetree.rst
- references/pynq_packages/pynq.gpio.rst
- references/pynq_packages/pynq.interrupt.rst
- references/pynq_packages/pynq.lib.rst
- references/pynq_packages/pynq.metadata.rst
- references/pynq_packages/pynq.mmio.rst
- references/pynq_packages/pynq.overlay.rst
- references/pynq_packages/pynq.pl.rst
- references/pynq_packages/pynq.pl_server.rst
- references/pynq_packages/pynq.pmbus.rst
- references/pynq_packages/pynq.ps.rst
- references/pynq_packages/pynq.registers.rst
- references/pynq_packages/pynq.uio.rst
- references/pynq_packages/pynq.utils.rst

- references/pynq_remote/pynq_cpp/
- references/pynq_remote/cpp_index.rst
- references/pynq_remote/cppindex.rst
- references/pynq_remote/env_variables.rst
- references/pynq_remote/image_build.rst
- references/pynq_remote/quickstart.rst
- references/pynq_remote/remote_device.rst
- references/pynq_remote/status.rst
- references/pynq_remote/troubleshooting.rst
