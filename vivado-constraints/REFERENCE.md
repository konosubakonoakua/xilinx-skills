# Vivado XDC 约束完整参考

来自 UG903（v2025.2）的完整语法、示例和属性表。

## 1. 时钟定义完整语法

### create_clock
```tcl
create_clock -period <period_ns> [-name <name>] [-waveform {<rise> <fall>}] \
    [-add] [<objects>]
```
| 选项 | 描述 |
|------|------|
| `-period` | 时钟周期（纳秒）（必需）|
| `-name` | 时钟名称（如果省略默认为端口/引脚名称）|
| `-waveform` | {rise_time fall_time}（纳秒）。默认：{0 period/2} = 50% 占空比 |
| `-add` | 添加时钟到同一对象（一个端口多个时钟）|
| `<objects>` | 端口或引脚。虚拟时钟省略 |

### create_generated_clock
```tcl
create_generated_clock -source <master_pin_or_port> [-name <name>] \
    [-divide_by <N>] [-multiply_by <N>] [-edges {<edge_list>}] \
    [-edge_shift {<shift_list>}] [-combinational] [-duty_cycle <pct>] \
    [-invert] [-master_clock <clock>] [-add] [-quiet] <source_object>
```
| 选项 | 描述 |
|------|------|
| `-source` | 主时钟传播通过的引脚/端口（**不是**时钟对象）|
| `-divide_by` | 整数频率分频器 |
| `-multiply_by` | 整数频率倍频器 |
| `-edges` | 生成波形的 主时钟边沿索引（例如 {1 3 5}）|
| `-edge_shift` | 每个边沿的相移（纳秒）（与 -edges 数量相同）|
| `-combinational` | 仅跟踪从主时钟的组合路径 |
| `-duty_cycle` | 占空比百分比（与 -multiply_by 一起使用）|
| `-invert` | 反转输出波形 |
| `-master_clock` | 当 -source 引脚上有多个时钟时消除歧义 |
| `-add` | 添加生成时钟（同一对象上多个）|

### 自动派生时钟 CMB 单元

| 7 Series | UltraScale / UltraScale+ |
|----------|-------------------------|
| MMCM* / PLL* | MMCM* / PLL* |
| BUFR | BUFG_GT / BUFGCE_DIV |
| PHASER* | GT*_COMMON / GT*_CHANNEL / IBUFDS_GTE3 |
| | BITSLICE_CONTROL / RX*_BITSLICE |
| | ISERDESE3 |

### 时钟重命名限制
- 仅自动派生时钟可以重命名
- 必须在 CMB 输出引脚上重命名
- 不能使用 -edges/-edge_shift/-divide_by/-multiply_by/-combinational/-duty_cycle/-invert（这些创建**新**时钟）
- 主时钟和用户定义的生成时钟**不能**重命名

---

## 2. I/O 延迟完整示例

### SDR 输入 — 所有变体
```tcl
# min 和 max（单个值）
set_input_delay -clock sysClk 2 [get_ports DIN]

# 分开 min/max
set_input_delay -clock sysClk -max 4 [get_ports DIN]
set_input_delay -clock sysClk -min 1 [get_ports DIN]

# 相对于虚拟时钟
create_clock -name clk_port_virt -period 10
set_input_delay -clock clk_port_virt 2 [get_ports DIN]

# 相对于下降时钟边沿
set_input_delay -clock sysClk -clock_fall 3 [get_ports DIN]
```

### DDR 输入 — 完整模板
```tcl
create_clock -name clk_ddr -period 6 [get_ports DDR_CLK_IN]
# 上升沿数据
set_input_delay -clock clk_ddr -max 2.1 [get_ports DDR_IN]
set_input_delay -clock clk_ddr -min 0.9 [get_ports DDR_IN]
# 下降沿数据（必须在同一端口上对第二个集使用 -add_delay）
set_input_delay -clock clk_ddr -max 1.9 [get_ports DDR_IN] -clock_fall -add_delay
set_input_delay -clock clk_ddr -min 1.1 [get_ports DDR_IN] -clock_fall -add_delay
```

### SDR 输出 — 所有变体
```tcl
set_output_delay -clock sysClk 6 [get_ports DOUT]

# 分开 min/max
set_output_delay -clock sysClk -max 6 [get_ports DOUT]
set_output_delay -clock sysClk -min 1 [get_ports DOUT]

# 虚拟时钟
create_clock -name clk_port_virt -period 10
set_output_delay -clock clk_port_virt 6 [get_ports DOUT]
```

### DDR 输出 — 完整模板
```tcl
create_clock -name clk_ddr -period 6 [get_ports DDR_CLK_IN]
set_output_delay -clock clk_ddr -max 2.1 [get_ports DDR_OUT]
set_output_delay -clock clk_ddr -min 0.9 [get_ports DDR_OUT]
set_output_delay -clock clk_ddr -max 1.9 [get_ports DDR_OUT] -clock_fall -add_delay
set_output_delay -clock clk_ddr -min 1.1 [get_ports DDR_OUT] -clock_fall -add_delay
```

### STARTUPE3 内部引脚（UltraScale+）
```tcl
# 从 STARTUPE3 输入
create_generated_clock -name clk_sck -source [get_pins -hierarchical *axi_quad_spi_0/ext_spi_clk] \
    [get_pins STARTUP/CCLK] -edges {3 5 7}
set_input_delay -clock clk_sck -max 7 [get_pins STARTUP/DATA_IN[*]] -clock_fall
set_input_delay -clock clk_sck -min 1 [get_pins STARTUP/DATA_IN[*]] -clock_fall

# 输出到 STARTUPE3
set_output_delay -clock clk_sck -max 6 [get_pins STARTUP/DATA_OUT[*]]
set_output_delay -clock clk_sck -min 1 [get_pins STARTUP/DATA_OUT[*]]
```

---

## 3. 时序异常完整语法

### set_multicycle_path
```tcl
set_multicycle_path <path_multiplier> [-setup|-hold] [-start|-end] \
    [-from <startpoints>] [-to <endpoints>] [-through <pins|cells|nets>] \
    [-rise_from|-fall_from|-rise_to|-fall_to] [-quiet]
```

| 选项 | Setup 默认 | Hold 默认 |
|------|-----------|-----------|
| （无标志）| 移动 capture 边沿（目标时钟）| 移动 launch 边沿（源时钟）|
| `-start`| 移动 launch 边沿（源时钟）向后 | N/A（默认已经是源）|
| `-end`| N/A（默认已经是目标）| 移动 capture 边沿（目标时钟）向后 |

### set_false_path
```tcl
set_false_path [-setup|-hold] [-from <startpoints>] [-to <endpoints>] \
    [-through <pins|ports|nets>] [-rise_from|-fall_from|-rise_to|-fall_to] \
    [-reset_path] [-quiet]
```

### set_max_delay / set_min_delay
```tcl
set_max_delay <delay_ns> [-datapath_only] [-from <startpoints>] [-to <endpoints>] \
    [-through <pins|ports|nets>] [-rise_from|-fall_from|-rise_to|-fall_to] \
    [-reset_path] [-quiet]

set_min_delay <delay_ns> [-from <startpoints>] [-to <endpoints>] \
    [-through <pins|ports|nets>] [-rise_from|-fall_from|-rise_to|-fall_to] \
    [-reset_path] [-quiet]
```

### set_case_analysis
```tcl
set_case_analysis <value> <pins_or_ports>
```
| 值 | 效果 |
|-----|------|
| `0`、`zero` | 引脚/端口保持在逻辑 0 |
| `1`、`one` | 引脚/端口保持在逻辑 1 |
| `rise`、`rising` | 仅分析上升转换 |
| `fall`、`falling` | 仅分析下降转换 |

### set_disable_timing
```tcl
set_disable_timing [-from <lib_pin>] [-to <lib_pin>] [-quiet] [-verbose] <objects>
```
- 引脚名称必须是**库单元引脚名称**，而非设计引脚名称
- 无 `-from`/`-to`：禁用单元所有弧
- 使用 `report_disable_timing` 审查

### set_bus_skew
```tcl
set_bus_skew -from <startpoints> -to <endpoints> [-through <pins|nets>] <value_ns>
```
- `-from` 和 `-to` 都必需
- 至少需要 2 个起点和 2 个终点
- 值应 > 0.5 * min(src_period, dst_period)
- 仅由 `route_design` 优化
- **不**干扰时序异常优先级

---

## 4. 物理约束属性

### I/O 约束
| 属性 | 值 | 描述 |
|------|-----|------|
| `IOSTANDARD` | LVCMOS33, LVCMOS25, LVCMOS18, LVDS, HSTL_I, SSTL15 等 | I/O 电压标准 |
| `PACKAGE_PIN` | 引脚名称（例如 A14）| 物理引脚位置 |
| `DRIVE` | 4, 8, 12, 16 (mA) | 输出驱动强度 |
| `SLEW` | SLOW, FAST | 输出转换率 |
| `IN_TERM` | NONE, UNTUNED_SPLIT_40/50/60 | 输入端接 |
| `DIFF_TERM` | TRUE, FALSE | 100 欧姆差分端接 |
| `KEEPER` | TRUE, FALSE | 弱驱动保持值 |
| `PULLTYPE` | PULLUP, PULLDOWN, NONE | 拉电阻 |
| `DCI_CASCADE` | 在 IOBANK 对象上设置 | 主/从 bank DCI |
| `INTERNAL_VREF` | 电压值 | IO bank 内部 Vref |
| `IODELAY_GROUP` | 组名 | IDELAY/ODELAY 分组 |
| `IOB` | TRUE, FALSE | 将 FF 打包到 IOB |
| `IOB_TRI_REG` | TRUE, FALSE | HDIO IOB 中的三态 FF（UltraScale+）|

**示例：完整 I/O 约束集**
```tcl
set_property PACKAGE_PIN A14 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports clk]

set_property PACKAGE_PIN B15 [get_ports {data[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {data[0]}]
set_property DRIVE 12 [get_ports {data[0]}]
set_property SLEW FAST [get_ports {data[0]}]
```

### 布局约束
| 属性 | 描述 | 示例 |
|------|------|------|
| `LOC` | 将单元放置在站点 | `set_property LOC RAMB18_X0Y10 [get_cells u_ctrl0/ram0]` |
| `BEL` | 在 slice 内将单元放置在 BEL | `set_property BEL C5LUT [get_cells u_ctrl0/lut0]` |
| `PBLOCK` | 只读 — 单元的 Pblock 分配 | 使用 `add_cells_to_pblock` 代替 |
| `PROHIBIT` | 阻止站点使用 | `set_property PROHIBIT TRUE [get_sites {RAMB18_X0Y*}]` |
| `LUTNM` | 共同放置两个 LUT（跨层次）| `set_property LUTNM L0 [get_cells {u_ctrl0/dmux0 u_ctrl0/dmux1}]` |
| `HLUTNM` | 共同放置两个 LUT（相同层次）| 与 LUTNM 相同语法 |
| `IS_LOC_FIXED` | 将 LOC 提升为固定 | `set_property IS_LOC_FIXED TRUE [get_cells reg0]` |
| `IS_BEL_FIXED` | 将 BEL 提升为固定 | `set_property IS_BEL_FIXED TRUE [get_cells reg0]` |
| `LOCK_PINS` | 锁定 LUT 输入到物理引脚映射 | `set_property LOCK_PINS {I0:A5 I1:A6} [get_cells myLUT]` |

**重要：** 同时分配 BEL 和 LOC 时，先分配 BEL，然后分配 LOC。

### 布线约束
| 属性 | 描述 |
|------|------|
| `ROUTE` | 只读 — 布线节点序列 |
| `IS_ROUTE_FIXED` | 标记整个网络路由为固定 |
| `FIXED_ROUTE` | 网络路由的固定部分 |

```tcl
# 固定网络布线
set_property IS_ROUTE_FIXED TRUE [get_nets netA]
# 或固定特定路由路径
set_property FIXED_ROUTE { CLBLL_LL_CQ ... IMUX_L11 CLBLL_LL_A4 } [get_nets netA]
```

### 网表约束
| 属性 | 描述 |
|------|------|
| `CLOCK_DEDICATED_ROUTE` | FALSE = 允许非专用时钟布线（最后手段）|
| `MARK_DEBUG` | 为 ILA 探针保留网络 |
| `DONT_TOUCH` | 防止综合和实现中的优化。使用 `reset_property` 移除（设置为 0 **不**起作用）|
| `LOCK_PINS` | 修复 LUT 逻辑→物理引脚映射 |

### 配置约束
```tcl
set_property CONFIG_MODE M_SELECTMAP [current_design]
set_property BITSTREAM.GENERAL.DEBUGBITSTREAM Yes [current_design]
set_property BITSTREAM.GENERAL.CRC Disable [current_design]
```

---

## 5. 约束作用域参考

### 工程模式
```tcl
# 作用域到模块（此模块的所有实例）
set_property SCOPED_TO_REF uart_tx_ctl [get_files uart_tx_ctl.xdc]

# 作用域到特定实例
set_property SCOPED_TO_CELLS uart_tx_i0/uart_tx_ctl_i0 [get_files uart_tx_ctl.xdc]

# 两者（模块内的实例）
set_property SCOPED_TO_REF uart_tx [get_files uart_tx_ctl.xdc]
set_property SCOPED_TO_CELLS uart_tx_ctl_i0 [get_files uart_tx_ctl.xdc]
```

### 非工程模式
```tcl
read_xdc -ref uart_tx_ctl uart_tx_ctl.xdc
read_xdc -cells uart_tx_i0/uart_tx_ctl_i0 uart_tx_ctl.xdc
read_xdc -ref uart_tx -cells uart_tx_ctl_i0 uart_tx_ctl.xdc
```

### 作用域查询行为
| 命令 | 在作用域上下文中 |
|------|-------------------|
| `get_cells/get_nets/get_pins` | 限于作用域实例和子级别 |
| `get_ports` | 如果直接连接返回顶层端口；否则返回层次引脚 |
| `all_inputs/all_outputs` | 在作用域 XDC 中**不可用** |
| `all_ffs/all_latches/all_registers/all_rams/all_dsps/all_hsios` | 仅限作用域实例 |
| `get_clocks/all_clocks` | **不**作用域 — 返回所有设计时钟 |
| `all_fanin/all_fanout` | 遍历作用域设计，在边界停止 |

### 作用域时序约束规则
1. **不要**定义将在顶层创建的时钟
2. 通过以下方式查询时钟：`set blockClock [get_clocks -of_objects [get_ports clkIn]]`
3. 仅在端口直接连接到顶层端口且 IP 内部有 IO 缓冲器时指定 I/O 延迟
4. **不要**在未绑定到 IP 的时钟之间定义时序异常
5. **不要**按名称引用时钟（名称可能随顶层上下文变化）
6. **不要**添加布局约束如果块可能被多次实例化

---

## 6. RPM（相对放置宏）

### Verilog 语法
```verilog
(* U_SET = "uset0", RLOC = "X0Y0" *) FD my_reg (.C(clk), .D(d0), .Q(q0));
(* HU_SET = "huset0", RLOC = "X0Y0" *) FD other_reg (.C(clk), .D(d1), .Q(q1));
```

### TCL 宏命令
```tcl
# 创建宏（XDC 替代 RPM）
create_macro my_macro
update_macro my_macro {cell1 X0Y0 cell2 X1Y0 cell3 X0Y1}

# 设置原点
set_property RLOC_ORIGIN X10Y20 [get_cells my_macro]
```

### RPM 规则
- U_SET：无论层次结构如何分组单元
- HU_SET：层次结构限定的集合名称
- H_SET：由层次结构 + RLOC 隐含
- 必须在 HDL 中定义（**不是** XDC）
- 保持包含 RPM 的模块层次结构边界（使用 KEEP_HIERARCHY）