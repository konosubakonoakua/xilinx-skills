# Vivado 仿真完整参考

来自 UG900（v2025.2）的完整命令语法、属性表和高级流程。

## 1. xsim 三步流程 — 完整语法

### xvlog（Verilog/SystemVerilog 编译器）
```tcl
xvlog [-d <macro>[=<value>]]       ;# 定义宏
      [-f <file>]                  ;# 从文件读取选项
      [-i <include_path>]          ;# Include 搜索路径
      [-L <library>]               ;# 目标库（默认：work）
      [--include <path>]           ;# 额外的 include 路径
      [--define <macro>=<value>]   ;# 定义宏（长形式）
      [-sv]                        ;# 启用 SystemVerilog
      [-v <library_file>]          ;# Verilog 库文件
      [-y <library_dir>]           ;# Verilog 库目录
      [--relax]                    ;# 放宽严格语言检查
      [-log <file>]                ;# 日志文件
      [-nolog]                     ;# 抑制日志文件
      [-work <library>]            ;# 工作库名称
      [--nosignalhandlers]         ;# 禁用信号处理程序
      <filepath>
```

### xvhdl（VHDL 编译器）
```tcl
xvhdl [-f <file>]                  ;# 从文件读取选项
      [-L <library>]               ;# 目标库
      [-93 | -2008]                ;# VHDL 标准（1993 或 2008）
      [--relax]                    ;# 放宽严格检查
      [-log <file>]                ;# 日志文件
      [-nolog]                     ;# 抑制日志
      [-work <library>]            ;# 工作库名称
      <filepath>
```

### xelab（Elaborator/链接器）
```tcl
xelab [-d <macro>[=<value>]]       ;# Verilog define
      [-debug <level>]             ;# off | line | typical | all
      [-f <file>]                  ;# 选项文件
      [-generic_top <param=val>]   ;# 覆盖 VHDL 通用参数
      [-i <include_path>]          ;# Include 路径
      [-L <library>]               ;# 库搜索顺序
      [-log <file>]                ;# 日志文件
      [-mt <N>]                    ;# 多线程：auto | off | 2 | 4 | 8
      [-nolog]                     ;# 抑制日志
      [-O0 | -O1 | -O2 | -O3]      ;# 优化级别
      [-override_timeunit]         ;# 用 -timescale 覆盖
      [-prj <file>]                ;# 项目文件
      [-pulse_e <value>]           ;# 脉冲错误限制（时序仿真）
      [-pulse_r <value>]           ;# 脉冲拒绝限制（时序仿真）
      [-R]                         ;# Elaborate 后立即运行
      [-rangecheck]                ;# 启用 VHDL 范围检查
      [-relax]                    ;# 放宽严格检查
      [-s <snapshot_name>]         ;# 输出快照名称
      [-sdfroot <instance>]        ;# SDF 反标注根
      [-timescale <ts>]            ;# 默认时间刻度（例如 1ns/1ps）
      [-transport_int_delays]      ;# 传输互连延迟
      [-maxdelay | -mindelay | -typdelay]  ;# SDF 延迟类型
      [-stat]                      ;# 打印 Elaborate 统计
      <design_units> [glbl]
```

### xsim（仿真器）
```tcl
xsim <snapshot_name>
     [-f <file>]                   ;# 选项文件
     [-gui]                        ;# 启动 GUI
     [-key <file>]                 ;# 波形配置的 Keyfile
     [-log <file>]                 ;# 日志文件
     [-nolog]                     ;# 抑制日志
     [-maxdeltaid <N>]             ;# 最大 delta 周期迭代
     [-onerror <stop|quit>]        ;# 错误行为
     [-R | -runall]                ;# 运行全部（直到 $finish）
     [-stats]                      ;# 打印仿真统计
     [-sv_seed <value>]           ;# SystemVerilog 随机种子
     [-t <tcl_file>]               ;# TCL 批处理脚本
     [-testplusarg <arg>]          ;# $test$plusargs / $value$plusargs
     [-tl]                         ;# 启用 Tcl 行编辑
     [-tp]                         ;# 启用 Tcl 性能分析
     [-view <wdb_file>]           ;# 打开波形数据库
     [-wdb <wdb_file>]            ;# 输出波形数据库文件
```

---

## 2. launch_simulation 完整语法

```tcl
launch_simulation
    [-mode <behavioral | post-synthesis | post-implementation>]
    [-type <functional | timing>]
    [-scripts_only]                ;# 生成脚本但不运行
    [-absolute_path]               ;# 脚本中使用绝对路径
    [-install_path <path>]         ;# 仿真器安装路径覆盖
    [-quiet] [-verbose]
```

**默认：** `-mode behavioral`

**有效组合：**
| 模式 | 类型 | 描述 |
|------|------|------|
| behavioral | (N/A) | RTL 仿真 |
| post-synthesis | functional | 综合网表，无时序 |
| post-synthesis | timing | 综合网表 + SDF（罕见）|
| post-implementation | functional | 实现网表，无时序 |
| post-implementation | timing | 实现网表 + SDF（最常见时序仿真）|

---

## 3. 仿真运行时命令

### run / 控制
```tcl
run <time><unit>                   ;# 运行指定时间（例如 run 100ns）
run -all                           ;# 运行直到 $finish 或断点
restart                            ;# 重置到时间 0
step                               ;# 单步一条语句
step <N>                           ;# 单步 N 条语句
current_time                       ;# 返回当前仿真时间
```

### 信号检查
```tcl
get_objects [-r] [<pattern>]       ;# 列出对象（-r 递归）
get_value <signal>                 ;# 读取信号值
set_value <signal> <value>        ;# 设置信号值（非持久）
report_values [-all]               ;# 报告信号值
```

### add_force（信号强制）
```tcl
add_force <signal> <value>
    [-radix <bin|hex|dec|oct|unsigned|ascii>]
    [-repeat_every <time>]
    [-cancel_after <time>]
    {<value> [<time_offset>]}...   ;# 值序列

# 示例：
add_force clk {0} {1 5ns} -repeat_every 10ns     ;# 时钟
add_force rst {1} {0 100ns}                        ;# 复位脉冲
add_force -radix hex data 0xAB                     ;# 十六进制值
remove_forces <signal>                              ;# 移除强制
```

### 波形命令
```tcl
add_wave <signal>                  ;# 添加到波形查看器
add_wave -r /                      ;# 递归添加所有信号
log_wave -r /                      ;# 记录所有信号到 WDB
log_wave <signal>                  ;# 记录特定信号
```

### 断点
```tcl
add_bp <file> <line>               ;# 源码行断点
add_bp -condition {<expr>}         ;# 条件断点
remove_bp <id>                     ;# 移除断点
remove_bp -all                     ;# 移除所有断点
report_bps                         ;# 列出断点
```

### SAIF/VCD 命令
```tcl
# SAIF（开关活动交换格式）
open_saif <file>                   ;# 打开 SAIF 文件用于写入
log_saif [get_objects -r *]        ;# 记录开关活动
log_saif <signal_list>             ;# 记录特定信号
close_saif                         ;# 关闭 SAIF 文件

# VCD（值变化转储）
open_vcd <file>                    ;# 打开 VCD 文件用于写入
log_vcd [get_objects -r *]         ;# 记录所有值变化
log_vcd <signal_list>              ;# 记录特定信号
close_vcd                          ;# 关闭 VCD 文件
```

---

## 4. 网表生成命令

### write_verilog
```tcl
write_verilog [-mode <mode>]       ;# funcsim | timesim | design | synth_stub | pin_planning
              [-cell <cell>]       ;# 仅为此单元写入
              [-sdf_anno <bool>]   ;# 包含 SDF 反标注（timesim）
              [-sdf_file <file>]   ;# 显式 SDF 文件路径用于反标注
              [-rename_top <name>] ;# 重命名顶层模块
              [-process_corner <fast|slow>]  ;# 工艺角
              [-force]             ;# 覆盖现有文件
              [-include_xilinx_libs]  ;# 包含 Xilinx 库模块
              [-write_all_overrides]  ;# 写入所有参数覆盖
              <file>
```

### write_vhdl
```tcl
write_vhdl [-mode <mode>]         ;# funcsim | design | synth_stub
           [-cell <cell>]         ;# 为特定单元写入
           [-rename_top <name>]   ;# 重命名顶层实体
           [-force]               ;# 覆盖现有
           [-arch_only]           ;# 仅架构（无实体）
           <file>
```

### write_sdf
```tcl
write_sdf [-cell <cell>]          ;# 为特定单元写入
          [-rename_top <name>]    ;# 重命名顶层实例
          [-process_corner <fast|slow>]  ;# 工艺角（默认：slow）
          [-force]                ;# 覆盖现有
          <file>
```

---

## 5. compile_simlib 完整语法

```tcl
compile_simlib
    [-simulator <questa|modelsim|vcs|xcelium|riviera|activehdl>]
    [-simulator_exec_path <path>]  ;# 仿真器可执行文件路径
    [-family <all|artix7|kintex7|virtex7|zynq|kintexu|virtexu|...>]
    [-language <all|verilog|vhdl>]
    [-library <lib_list>]          ;# 要编译的特定库
    [-directory <path>]             ;# 输出目录
    [-force]                       ;# 重新编译全部
    [-no_ip_compile]               ;# 跳过 IP 库编译
    [-32bit]                       ;# 32 位编译
    [-gcc_install_dir <path>]      ;# SystemC 的 GCC 安装
    [-verbose]
    [-quiet]
```

**典型用法：**
```tcl
compile_simlib -simulator questa \
    -directory /tools/sim_libs/questa \
    -family all -language all -force
```

---

## 6. export_simulation 完整语法

```tcl
export_simulation
    [-simulator <questa|modelsim|vcs|xcelium|riviera|activehdl|xsim>]
    [-directory <path>]            ;# 输出目录
    [-of_objects <filesets>]        ;# 特定文件集
    [-ip_user_files_dir <path>]    ;# IP 用户文件目录
    [-ipstatic_source_dir <path>]  ;# IP 静态源目录
    [-lib_map_path <path>]         ;# 编译库路径
    [-use_ip_compiled_libs]        ;# 使用预编译 IP 库
    [-force]                       ;# 覆盖现有
    [-generate_hier_access]        ;# 生成层次访问
    [-absolute_path]               ;# 使用绝对路径
    [-quiet] [-verbose]
```

---

## 7. 仿真属性完整列表

### xsim 属性（在仿真文件集上设置）

**编译：**
| 属性 | 值 | 默认值 |
|------|-----|--------|
| `xsim.compile.xvlog.more_options` | 字符串 | "" |
| `xsim.compile.xvhdl.more_options` | 字符串 | "" |
| `xsim.compile.xvlog.nosort` | 布尔 | false |

**Elaborate：**
| 属性 | 值 | 默认值 |
|------|-----|--------|
| `xsim.elaborate.debug_level` | off, typical, all | typical |
| `xsim.elaborate.xelab.more_options` | 字符串 | "" |
| `xsim.elaborate.mt_level` | auto, off, 2, 4, 8 | auto |
| `xsim.elaborate.rangecheck` | 布尔 | false |
| `xsim.elaborate.load_glbl` | 布尔 | true |

**仿真：**
| 属性 | 值 | 默认值 |
|------|-----|--------|
| `xsim.simulate.runtime` | 时间字符串 | 1000ns |
| `xsim.simulate.log_all_signals` | 布尔 | false |
| `xsim.simulate.wdb` | 文件名 | "" |
| `xsim.simulate.saif` | 文件名 | "" |
| `xsim.simulate.saif_scope` | 字符串 | "" |
| `xsim.simulate.saif_all_signals` | 布尔 | false |
| `xsim.simulate.xsim.more_options` | 字符串 | "" |
| `xsim.simulate.tcl.post` | 文件名 | "" |
| `xsim.simulate.custom_tcl` | 文件名 | "" |

### 第三方仿真器属性

**Questa/ModelSim：**
| 属性 | 描述 |
|------|------|
| `questa.compile.vlog.more_options` | 额外 vlog 选项 |
| `questa.compile.vcom.more_options` | 额外 vcom 选项 |
| `questa.elaborate.vsim.more_options` | 额外 vsim elaborate 选项 |
| `questa.simulate.vsim.more_options` | 额外 vsim 仿真选项 |
| `questa.simulate.runtime` | 仿真运行时 |
| `questa.simulate.log_all_signals` | 记录所有信号 |

**VCS：**
| 属性 | 描述 |
|------|------|
| `vcs.compile.vlogan.more_options` | 额外 vlogan 选项 |
| `vcs.compile.vhdlan.more_options` | 额外 vhdlan 选项 |
| `vcs.elaborate.vcs.more_options` | 额外 VCS elaborate 选项 |
| `vcs.simulate.vcs.more_options` | 额外 VCS 仿真选项 |
| `vcs.simulate.runtime` | 仿真运行时 |

**Xcelium：**
| 属性 | 描述 |
|------|------|
| `xcelium.compile.xmvlog.more_options` | 额外 xmvlog 选项 |
| `xcelium.compile.xmvhdl.more_options` | 额外 xmvhdl 选项 |
| `xcelium.elaborate.xmelab.more_options` | 额外 xmelab 选项 |
| `xcelium.simulate.xmsim.more_options` | 额外 xmsim 选项 |
| `xcelium.simulate.runtime` | 仿真运行时 |

---

## 8. Vivado 仿真器语言支持

| 语言 | 标准 | 备注 |
|------|------|------|
| Verilog | IEEE 1364-2001 | 完整支持 |
| Verilog | IEEE 1364-2005 | 完整支持 |
| SystemVerilog | IEEE 1800-2012 | 完整支持 |
| SystemVerilog | IEEE 1800-2017 | 部分支持 |
| VHDL | IEEE 1076-1993 | 完整支持 |
| VHDL | IEEE 1076-2008 | 完整支持 |
| 混合语言 | Verilog/SV + VHDL | 通过端口映射支持 |

### 加密支持
| 标准 | 描述 |
|------|------|
| IEEE 1735-2014 | IP 加密（推荐 V2）|
| Xilinx 专有 | 传统加密 |

### SystemVerilog 覆盖率（xsim）
- 断言：`assert`、`assume`、`cover`（立即和并发）
- 功能覆盖率：`covergroup`、`coverpoint`、`cross`
- 约束随机：`rand`、`randc`、`constraint`
- 类、接口、包：完整支持
- DPI-C：SystemVerilog 到 C/C++ 接口

---

## 9. 时序仿真检查清单

```
1. 生成网表：
   write_verilog -mode timesim -sdf_anno true -force <file>.v
   write_sdf -force <file>.sdf

2. 编译：
   xvlog <file>.v $XILINX_VIVADO/data/verilog/src/glgl.v
   xvlog tb.v

3. Elaborate：
   xelab tb_top glbl -debug typical \
       -transport_int_delays -pulse_r 0 -pulse_e 0 \
       -s timing_snap

4. 仿真：
   xsim timing_snap -runall

5. 常见问题：
   - 缺少 glbl.v → "undefined module: glbl"
   - 错误的 SDF 根 → 时序未反标注
   - 缺少 -transport_int_delays → 脉冲行为不正确
   - 测试平台时序太紧 → setup/hold 违规
```