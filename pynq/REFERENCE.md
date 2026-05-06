# PYNQ 参考手册

## 板卡 .spec 文件格式

`.spec` 文件是板卡构建的核心入口，定义架构、BSP、bitstream 路径和软件包列表：

```makefile
# ARCH_<BOARD> := 目标架构 (aarch64 / arm)
# BSP_<BOARD>  := BSP 文件 (留空则使用默认 PetaLinux 构建新的 BSP)
# BITSTREAM_<BOARD> := 默认加载的 bitstream 路径 (相对于 base/)
# FPGA_MANAGER_<BOARD> := 是否启用 FPGA Manager (1: 启用, 0: 禁用)
# STAGE4_PACKAGES_<BOARD> := RootFS 阶段要安装的软件包列表

ARCH_Pynq-IMPCAS-ZU15 := aarch64
BSP_Pynq-IMPCAS-ZU15 :=
BITSTREAM_Pynq-IMPCAS-ZU15 := base/base.bit
FPGA_MANAGER_Pynq-IMPCAS-ZU15 := 1

STAGE4_PACKAGES_Pynq-IMPCAS-ZU15 := helper proxy bashrc uenv vimrc
STAGE4_PACKAGES_Pynq-IMPCAS-ZU15 += pynq xrt
```

## Overlay 代码示例

### `__init__.py`

```python
__author__ = "Rafael.Ren"
__copyright__ = "Copyright 2025, IMPCAS"
__email__ = "rafael.ren@foxmail.com"

from .base import BaseOverlay
```

### `base.py` — 自定义 BaseOverlay

```python
import pynq
import os
class BaseOverlay(pynq.Overlay):
    """Custom base overlay integrating hierarchy logic and custom drivers for IMPCAS Beam Loss Monitor (ZU15)."""

    def __init__(self, bitfile, **kwargs):
        super().__init__(bitfile, **kwargs)
```

### Overlay API 速查

```python
from pynq import Overlay

# 加载 bitstream
ol = Overlay("base.bit")

# 查看 Overlay 内容
help(ol)

# 查看 IP 字典
print(ol.ip_dict)

# xsa overlay 加载
ol = Overlay("design.xsa")

# BaseOverlay
from pynq.overlays.base import BaseOverlay
base = BaseOverlay("base.bit")
```

## 脚本帮助

### flashsd.sh — SD 卡烧写

```
Usage: sudo ./flashsd.sh [-n|--dry-run] <image_path> <device_node> [bs_size]
Example: sudo ./flashsd.sh --dry-run ./pynq.img /dev/sdb 16 (16 = 16M block size)
```

### imgshell.sh — 镜像挂载编辑

```
Usage:
  imgshell.sh [options] <image> [selector]

Options:
  -h, --help         Show this help and exit
  --explore          EXPLORE MODE: Mount ALL partitions and open in GUI explorer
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
```

### pkgverify.sh — Package 验证

```
Usage:
  ./pkgverify.sh [options]

Core options:
  --packages-dir <dir>     Packages directory to verify
  --rootfs-tar <path>      Rootfs tar.gz path (aarch64 Ubuntu22)
  --pkgs <...>             Only verify selected packages (--pkgs p1 p2 p3)

Mode options:
  --mode <clean|reuse>     clean: fresh rootfs each run (default)
                           reuse: reuse rootfs under --workdir (fast, stateful)
  --reset-rootfs           In reuse mode, wipe+re-extract rootfs from --rootfs-tar
  --workdir <dir>          Work directory (required for reuse mode)
  --keep-workdir           Do not delete workdir at end (clean mode only)
  --no-cleanup             Do not remove /tmp/pkg_verify copied files in rootfs

PYNQ env injection:
  --board <name>           PYNQ_BOARD (default: Pynq-IMPCAS-ZU15)
  --python <bin>           PYNQ_PYTHON (default: python3.10)
  --jupyter <path>         PYNQ_JUPYTER_NOTEBOOKS (default: /home/xilinx/jupyter_notebooks)
  --pynq-version <ver>     PYNQ_VERSION (default: 3.1.2)
  --proxy <url>            PYNQ_PROXY_URL (default: empty)

Interactive debugging:
  --enter-chroot           Prepare rootfs and enter interactive aarch64 chroot shell
  --enter-on-fail[=stage]  Enter chroot when a step fails (stage: any | pre | qemu | post)
  --continue-on-fail       Do not stop at first failure; continue remaining packages

Utility:
  --list                   List all packages and exit
  --status                 Show workdir/rootfs status (requires --workdir)
```

### yoctoenv.sh — Yocto 环境激活

```
Usage: source scripts/yoctoenv.sh
```

## 参考文件索引

按使用场景分组，按需加载。

### 构建 PYNQ 镜像

- `references/pynq_remote/image_build.rst`
- `references/pynq_remote/quickstart.rst`
- `references/pynq_remote/status.rst`
- `references/pynq_remote/env_variables.rst`
- `references/pynq_remote/troubleshooting.rst`
- `references/appendix/sdcard.rst`

### 开发 Overlay（硬件设计）

- `references/overlay_design_methodology/overlay_design.rst`
- `references/overlay_design_methodology/overlay_tutorial.ipynb`
- `references/overlay_design_methodology/board_settings.rst`
- `references/overlay_design_methodology/pspl_interface.rst`
- `references/overlay_design_methodology/partial_reconfiguration.rst`
- `references/overlay_design_methodology/pynq_microblaze_subsystem.rst`

### PYNQ Python API（运行时开发）

- `references/pynq_libraries/overlay.rst`
- `references/pynq_libraries/pl.rst`
- `references/pynq_libraries/mmio.rst`
- `references/pynq_libraries/dma.rst`
- `references/pynq_libraries/gpio.rst`
- `references/pynq_libraries/interrupt.rst`
- `references/pynq_libraries/allocate.rst`
- `references/pynq_libraries/axigpio.rst`
- `references/pynq_libraries/axiiic.rst`
- `references/pynq_libraries/debugbridge.rst`
- `references/pynq_libraries/logictools.rst`
- `references/pynq_libraries/pmbus.rst`
- `references/pynq_libraries/pmod.rst`
- `references/pynq_libraries/psgpio.rst`
- `references/pynq_libraries/arduino.rst`
- `references/pynq_libraries/audio.rst`
- `references/pynq_libraries/video.rst`
- `references/pynq_libraries/grove.rst`
- `references/pynq_libraries/rpi.rst`
- `references/pynq_libraries/pynq_microblaze_subsystem.rst`
- `references/pynq_libraries/pynqmb_python.rst`
- `references/pynq_libraries/pynqmb_reference.rst`

### Python 打包与封装

- `references/overlay_design_methodology/python_overlay_api.rst`
- `references/overlay_design_methodology/python_packaging.rst`
- `references/overlay_design_methodology/python-c_integration.rst`
- `references/overlay_design_methodology/pynq_and_asyncio.rst`
- `references/overlay_design_methodology/pynq_utils.rst`

### PYNQ packages 开发

- `references/pynq_packages/pynq.overlay.rst`
- `references/pynq_packages/pynq.pl.rst`
- `references/pynq_packages/pynq.pl_server.rst`
- `references/pynq_packages/pynq.bitstream.rst`
- `references/pynq_packages/pynq.buffer.rst`
- `references/pynq_packages/pynq.devicetree.rst`
- `references/pynq_packages/pynq.gpio.rst`
- `references/pynq_packages/pynq.interrupt.rst`
- `references/pynq_packages/pynq.lib.rst`
- `references/pynq_packages/pynq.metadata.rst`
- `references/pynq_packages/pynq.mmio.rst`
- `references/pynq_packages/pynq.pmbus.rst`
- `references/pynq_packages/pynq.ps.rst`
- `references/pynq_packages/pynq.registers.rst`
- `references/pynq_packages/pynq.uio.rst`
- `references/pynq_packages/pynq.utils.rst`

### 板卡参考（Pynq-Z1 / Pynq-Z2 / ZCU104）

- `references/pynq_overlays/pynqz1.rst`
- `references/pynq_overlays/pynqz2.rst`
- `references/pynq_overlays/zcu104.rst`
- `references/pynq_overlays/loading_an_overlay.ipynb`

### 入门指南

- `references/getting_started/pynq_sdcard_getting_started.rst`
- `references/getting_started/pynq_z1_setup.rst`
- `references/getting_started/pynq_z2_setup.rst`
- `references/getting_started/zcu104_setup.rst`
- `references/getting_started/jupyter_notebooks.ipynb`
- `references/getting_started/jupyter_notebooks_advanced_features.ipynb`
- `references/getting_started/python_environment.ipynb`
- `references/getting_started/network_connection.rst`
- `references/getting_started/terminal.rst`
- `references/getting_started/other_boards.rst`
- `references/getting_started/alveo_getting_started.rst`
- `references/getting_started/pynq_alveo.rst`

### 远程设备与 C++ 开发

- `references/pynq_remote/remote_device.rst`
- `references/pynq_remote/cpp_index.rst`
- `references/pynq_remote/cppindex.rst`

### 附录

- `references/appendix/glossary.rst`
- `references/appendix/references.rst`
- `references/appendix/assign_a_static_ip.rst`
- `references/appendix/technology_backgrounder.rst`
- `references/appendix/verification.rst`
