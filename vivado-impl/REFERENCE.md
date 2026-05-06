# Vivado 实现完整参考

来自 UG904（v2025.2）的完整命令语法、属性表和高级流程。

## 1. 完整命令语法

### opt_design
```tcl
opt_design [-retarget] [-propconst] [-sweep] [-bram_power_opt] [-remap]
           [-aggressive_remap] [-resynth_remap] [-resynth_area] [-resynth_seq_area]
           [-directive <arg>] [-muxf_remap] [-hier_fanout_limit <arg>]
           [-bufg_opt] [-mbufg_opt] [-shift_register_opt] [-dsp_register_opt]
           [-srl_remap_modes <arg>] [-control_set_merge] [-control_set_opt]
           [-merge_equivalent_drivers] [-carry_remap] [-debug_log]
           [-property_opt_only] [-quiet] [-verbose]
```

### place_design（7 Series / UltraScale）
```tcl
place_design [-directive <arg>] [-no_timing_driven] [-timing_summary]
             [-unplace] [-post_place_opt] [-no_psip] [-sll_align_opt]
             [-no_bufg_opt] [-ultrathreads] [-quiet] [-verbose]
```

### place_design（Versal）
```tcl
place_design [-directive <arg>] [-subdirective <args>] [-no_timing_driven]
             [-timing_summary] [-unplace] [-no_psip] [-no_noc_opt]
             [-clock_vtree_type <arg>] [-net_delay_weight <arg>]
             [-quiet] [-verbose]
```

### phys_opt_design
```tcl
phys_opt_design [-fanout_opt] [-placement_opt] [-routing_opt]
                [-slr_crossing_opt] [-insert_negative_edge_ffs]
                [-restruct_opt] [-interconnect_retime] [-lut_opt] [-casc_opt]
                [-cell_group_opt] [-critical_cell_opt] [-dsp_register_opt]
                [-bram_register_opt] [-uram_register_opt] [-bram_enable_opt]
                [-shift_register_opt] [-hold_fix] [-aggressive_hold_fix]
                [-retime] [-force_replication_on_nets <args>]
                [-directive <arg>] [-critical_pin_opt] [-clock_opt]
                [-path_groups <args>] [-tns_cleanup] [-sll_reg_hold_fix]
                [-equ_drivers_opt] [-quiet] [-verbose]
```

### route_design
```tcl
route_design [-unroute] [-release_memory] [-nets <args>]
             [-physical_nets] [-pins <arg>]
             [-directive <arg>] [-tns_cleanup]
             [-no_timing_driven] [-preserve]
             [-delay] [-auto_delay] [-max_delay <arg>]
             [-min_delay <arg>] [-timing_summary] [-finalize]
             [-ultrathreads] [-eco]
             [-quiet] [-verbose]
```

### power_opt_design
```tcl
power_opt_design [-quiet] [-verbose]

# 控制范围
set_power_opt [-include_cells <args>] [-exclude_cells <args>]
               [-clocks <args>] [-cell_types <args>] [-quiet] [-verbose]
```

---

## 2. opt_design 基于属性的优化

| 属性 | 设置于 | 描述 |
|------|--------|------|
| `MUXF_REMAP` | MUXF 单元 | TRUE → 将 MUXF 转换为 LUT |
| `CARRY_REMAP` | CARRY 单元 | 整数 → 要转换为 LUT 的最大进位链长度 |
| `SRL_TO_REG` | SRL 单元 | TRUE → 将 SRL 转换为寄存器链 |
| `REG_TO_SRL` | 寄存器单元 | TRUE → 将寄存器链转换为 SRL |
| `SRL_STAGES_TO_REG_INPUT` | SRL 单元 | 1 = 从 SRL 输入拉出寄存器；-1 = 推入 SRL 输入 |
| `SRL_STAGES_TO_REG_OUTPUT` | SRL 单元 | 1 = 从 SRL 输出拉出寄存器；-1 = 推入 SRL 输出 |
| `LUT_REMAP` | LUT 单元 | TRUE → 折叠级联 LUT |
| `CONTROL_SET_REMAP` | 寄存器单元 | ENABLE/RESET/ALL/NONE → 重映射控制信号到 D 输入 |
| `EQUIVALENT_DRIVER_OPT` | 寄存器单元 | MERGE/KEEP → 强制/防止等效驱动器合并 |
| `CLOCK_BUFFER_TYPE` | 网络 | BUFG/BUFGCE/NONE → 插入/抑制时钟缓冲器 |
| `LUT_DECOMPOSE` | LUT5/LUT6 单元 | TRUE → 分解以减少拥塞 |

### OPT_MODIFIED 值
| opt_design 选项 | OPT_MODIFIED 值 |
|-----------------|-----------------|
| `-bufg_opt` | BUFG_OPT |
| `-carry_remap` | CARRY_REMAP |
| `-control_set_merge` | CONTROL_SET_MERGE |
| `-control_set_opt` | CONTROL_SET_OPT |
| `-hier_fanout_limit` | HIER_FANOUT_LIMIT |
| `-merge_equivalent_drivers` | MERGE_EQUIVALENT_DRIVERS |
| `-muxf_remap` | MUXF_REMAP |
| `-propconst` | PROPCONST |
| `-remap` | REMAP |
| `-resynth_remap` | REMAP |
| `-resynth_area` | RESYNTH_AREA |
| `-resynth_seq_area` | RESYNTH_AREA |
| `-retarget` | RETARGET |
| `-shift_register_opt` | SHIFT_REGISTER_OPT |
| `-sweep` | SWEEP |

### SRL 重映射模式
```tcl
# 将小 SRL 转换为寄存器（深度 ≤ N）
opt_design -srl_remap_modes {{max_depth_srl_to_ffs <depth>}}

# 将大寄存器链转换为 SRL（深度 ≥ N）
opt_design -srl_remap_modes {{min_depth_ffs_to_srl <depth>}}

# 按利用率目标自动平衡（0-100%）
opt_design -srl_remap_modes {{target_ff_util <ff%> target_lutram_util <lutram%>}}
```

---

## 3. PSIP（布局器中的物理综合）优化

| 优化 | 应用于 | PHYS_OPT_MODIFIED 值 |
|------|--------|---------------------|
| 自动流水线插入 | 网络 | AUTOPIPELINE |
| Block RAM 寄存器优化 | 单元 | BRAM_REGISTER_OPT |
| 控制集优化 | 单元 | CONTROL_SET_OPT |
| 关键单元优化 | 单元 | CRITICAL_CELL_OPT |
| DSP 寄存器优化 | 单元 | DSP_REGISTER_OPT |
| 等效驱动器重连 | 网络 | EQU_REWIRE_OPT |
| 扇出优化 | 网络 | FANOUT_OPT |
| 负边沿寄存器插入 | 单元 | INSERT_NEGEDGE |
| 布局优化 | 单元 | PLACEMENT_OPT |
| 基于属性的重定时 | 单元 | RETIMING |
| 移位寄存器优化 | 单元 | SHIFT_REGISTER_OPT |
| 移位寄存器转流水线 | 单元 | SHIFT_REGISTER_TO_PIPELINE |
| SLR 交叉优化 | 单元 | SLR_CROSSING_OPT |
| URAM 寄存器优化 | 单元 | URAM_REGISTER_OPT |
| 极高扇出优化 | 网络 | FANOUT_OPT |

### PSIP 相关属性
| 属性 | 描述 |
|------|------|
| `FORCE_MAX_FANOUT` | 无论 slack 如何，强制复制 |
| `MAX_FANOUT_MODE` | CLOCK_REGION / SLR / MACRO — 按物理区域复制 |
| `PSIP_RETIMING_FORWARD` | TRUE → 在 PSIP 中向前重定时 |
| `PSIP_RETIMING_BACKWARD` | TRUE → 在 PSIP 中向后重定时 |
| `PHYS_SRL2PIPELINE` | TRUE → 启用 SRL 转流水线优化 |
| `USER_SLL_REG` | TRUE → 引导 SLR 交叉 FF 优化 |

---

## 4. phys_opt_design 布局后 vs 布线后默认值

| 优化 | 布局后有效 | 布局后默认 | 布线后有效 | 布线后默认 |
|------|-----------|-----------|-----------|-----------|
| 关键单元 | Y（US/US+）| Y | Y（US/US+）| N |
| 扇出 | Y（US/US+）| Y | N | N/A |
| 极高扇出 | Y（US/US+）| Y | N | N/A |
| 互连重定时 | Y（Versal）| Y | Y（Versal）| Y |
| 关键单元组 | Y（Versal）| Y | Y（Versal）| N |
| 时钟 | Y（Versal）| Y | Y | Y |
| DSP 寄存器 | Y | Y | N | N/A |
| BRAM 寄存器 | Y | Y | N | N/A |
| URAM 寄存器 | Y | Y | N | N/A |
| 移位寄存器 | Y | Y | N | N/A |
| 关键引脚 | Y | Y | Y | Y |
| LUT 重构 | Y | Y | Y | N |
| 单 LUT | Y（Versal）| Y | Y（Versal）| Y |
| LUT 级联 | Y（Versal）| Y | Y（Versal）| N |
| 布局 | Y（US/US+）| Y | Y（US/US+）| Y |
| 布线 | N | N/A | Y | Y |
| BRAM 使能 | Y（US/US+）| N | N | N/A |
| Hold 修复 | Y | N | Y | N |
| 负边沿 FF 插入 | Y（US/US+）| N | N | N/A |
| Laguna Hold 修复 | N | N/A | Y（US/US+）| N |
| 强制网络复制 | Y（Versal）| N | N | N/A |
| SLR 交叉 | Y（US/US+）| Y | Y（US/US+）| Y |
| 等效驱动器重连 | Y（Versal）| N | N | N/A |

---

## 5. 增量实现参考

### read_checkpoint -incremental 完整语法
```tcl
read_checkpoint -incremental [-directive <arg>] [-auto_incremental]
                [-force_incr] [-fix_objects <cell_objects>]
                [-reuse_objects <cell_objects>]
                [-quiet] [-verbose] <file>
```

### 增量指令
| 指令 | 时序目标 | 重用策略 |
|------|----------|----------|
| `RuntimeOptimized` | 与参考 WNS 相同 | 最大重用（默认）|
| `TimingClosure` | 拆除失败路径 | 激进优化 |
| `Quick` | 无计时器 | 最快，需要 WNS > 1.0 ns |

### report_incremental_reuse 部分
1. **流程摘要** — 综合流程、自动增量、指令、目标 WNS、QoR 建议
2. **重用摘要** — 单元/网络/引脚/端口 匹配%、初始重用%、当前重用%、固定%
3. **参考检查点信息** — DCP 位置、Vivado 版本、记录的 WNS/WHS
4. **与参考运行比较** — WNS 和各阶段运行时间
5. **优化比较** — iphys_opt_design 重放重用/未重用计数
6. **命令比较** — 并排命令列表

### 自动增量脚本模式
```tcl
# 布线后，检查检查点是否足够好作为参考
if {[get_property SLACK [get_timing_path]] > -0.250} {
    file copy -force <postroute>.dcp <reference>.dcp
}
```

---

## 6. 拥塞分析

### 拥塞级别含义
| 级别 | 窗口大小 | 严重性 |
|------|----------|--------|
| 1 | 1x1 tiles | 极小 |
| 3 | 4x4 tiles | 低 |
| 5 | 32x32 tiles | **警告** — 预期时序影响 |
| 8+ | 256x256+ tiles | **关键** — 路由器提前退出 |

### 拥塞报告格式
```
INFO: [Route 35-449] Initial Estimated Congestion
       | Global Congestion | Long Congestion  | Short Congestion
Direction| Size | % Tiles  | Size | % Tiles  | Size | % Tiles
  NORTH | 32x32|   0.89   | 32x32|   1.00   | 32x32|   0.66
  SOUTH | 16x16|   0.68   | 32x32|   0.75   | 16x16|   0.53
  EAST  |  4x4 |   0.04   |  8x8 |   0.09   |  4x4 |   0.10
  WEST  |  8x8 |   0.18   |  8x8 |   0.09   | 16x16|   0.50
```

### 路由器挣扎症状
- 过度运行时间（每次迭代数小时）
- 大量重叠（数百/数千）
- Setup/hold slack 逐渐恶化
- 拥塞级别 ≥ 5 警告
- 生成 `tight_setup_hold_pins.txt` 文件

---

## 7. 交互式物理优化（iphys_opt_design）

### 将优化写入脚本
```tcl
# 保存 phys_opt_design 更改
write_iphys_opt_tcl [-place] [-quiet] [-verbose] <output_file>
# -place：包含布局信息以便布局后重放
```

### 读取和重放
```tcl
# 布局前重放（改装流程）
read_iphys_opt_tcl [-fanout_opt] [-critical_cell_opt] [-replicate_cell]
                   [-placement_opt] [-restruct_opt] [-forward_retime]
                   [-backward_retime] [-dsp_register_opt] [-bram_register_opt]
                   [-uram_register_opt] [-shift_register_opt]
                   [-shift_register_to_pipeline] [-auto_pipeline]
                   [-pipeline_to_shift_register] [-critical_pin_opt]
                   [-equ_drivers_opt] [-include_skipped_optimizations]
                   [-create_bufg] [-insert_negative_edge_ffs] [-hold_fix]
                   [-slr_crossing_opt] [-quiet] [-verbose] [<input>]
```

### 两种流程

**改装流程（布局前）：**
1. 原始运行：opt_design → place_design → phys_opt_design → write_iphys_opt_tcl
2. 重放运行：opt_design → read_iphys_opt_tcl → place_design → phys_opt_design

**重复流程（布局后）：**
1. 原始运行：opt_design → place_design → phys_opt_design → write_iphys_opt_tcl -place
2. 重放运行：opt_design → place_design → read_iphys_opt_tcl -place → phys_opt_design

### iphys_opt_design 命令
```tcl
iphys_opt_design [-fanout_opt] [-critical_cell_opt] [-replicate_cell]
                 [-reconnect] [-placement_opt] [-forward_retime]
                 [-backward_retime] [-net <arg>] -cluster <args>
                 -place_cell <args> [-dsp_register_opt]
                 [-bram_register_opt] [-uram_register_opt]
                 [-shift_register_opt] [-cell <arg>]
                 [-packing] [-unpacking] [-port <arg>] [-critical_pin_opt]
                 [-restruct_opt] [-equ_drivers_opt] [-skipped_optimization]
                 [-create_bufg] [-insert_negative_edge_ffs] [-hold_fix]
                 [-slr_crossing_opt] [-shift_register_to_pipeline]
                 [-auto_pipeline] [-pipeline_to_shift_register] [-quiet]
                 [-verbose]
```

---

## 8. ECO（工程变更单）流程

### 基本 ECO 模式
```tcl
# 打开已布线的检查点
open_checkpoint post_route.dcp

# 进行网表更改
create_cell -reference LUT2 new_lut
create_net new_net
connect_net -net new_net -objects {new_lut/O existing_cell/I0}

# 布局新单元
place_cell new_lut SLICE_X10Y20/A6LUT

# 用 ECO 模式布线
route_design -eco
# 或完成部分路由
route_design -finalize

# 验证
report_route_status
report_timing_summary
```

### 增量实现配合 ECO
```tcl
# ECO 更改后，使用 -eco 更快布线
route_design -eco
# 对于 UltraScale+ 带寄存器更改
route_design -finalize
```

## QoR 建议 — RTL 优化示例（UG906）

来自 `examples/ug906/` 中 `report_qor_suggestions` 的前后 RTL 示例。当用户遇到这些 RQS ID 时，读取特定的前后对比。

| RQS ID | 文件 | 问题 | 修复 |
|--------|------|------|------|
| TIMING-201 | `TIMING-201/before/single_sdp_ram.sv` → `after/single_sdp_ram.sv` | RAM LOW_LATENCY → 长时钟到输出 | 改为 HIGH_PERFORMANCE，启用输出寄存器 |
| TIMING-202 | `TIMING-202/before/wide_mulitplier.sv` → `after/wide_mulitplier.sv` | 宽乘法器关键路径 | 添加流水线寄存器级 |
| UTIL-203 | `UTIL-203/before/sp_rom.v` → `after/sp_rom.sv` | 宽/浅 ROM 使用过多 LUT | 重构为窄/深 ROM 以推断 BRAM |