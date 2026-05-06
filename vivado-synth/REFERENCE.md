# Vivado 综合完整参考

来自 UG901（v2025.2）的完整属性语法示例和参数表。

## 1. 所有综合属性 — Verilog 语法示例

### 预防属性

```verilog
// DONT_TOUCH — 防止优化，转发到 P&R
(* dont_touch = "yes" *) wire sig1;
(* dont_touch = "yes" *) module example_dt_ver (clk, In1, In2, out1);
(* dont_touch = "yes" *) example_dt_ver U0 (.clk(clk), .in1(a), .in2(b), .out1(c));

// KEEP — 防止信号吸收（仅综合，不转发到 P&R）
(* keep = "true" *) wire sig1;

// KEEP_HIERARCHY — 防止跨边界优化
(* keep_hierarchy = "yes" *) module bottom (in1, in2, in3, in4, out1, out2);
// 在实例上：
(* keep_hierarchy = "yes" *) bottom u0 (.in1(in1), .in2(in2), .out1(temp1));
// XDC：
set_property keep_hierarchy yes [get_cells u0]
// 推荐：KEEP_HIERARCHY=SOFT 优于 TRUE（允许常量传播）
```

### 资源推断

```verilog
// RAM_STYLE — block / distributed / registers / ultra / mixed / auto
(* ram_style = "block" *) reg [DATA_W-1:0] myram [DEPTH-1:0];
(* ram_style = "distributed" *) reg [7:0] small_mem [31:0];
// XDC: set_property ram_style block [get_cells myram]

// ROM_STYLE — block / distributed / ultra
(* rom_style = "distributed" *) reg [DATA_W-1:0] myrom [DEPTH-1:0];

// USE_DSP — yes / no / logic / simd
(* use_dsp = "yes" *) module test(clk, in1, in2, out1);
(* use_dsp = "no" *) reg [31:0] result;  // 保留在 fabric 中
// XDC: set_property use_dsp no [get_cells result]

// SHREG_EXTRACT — yes / no
(* shreg_extract = "no" *) reg [16:0] my_srl;

// SRL_STYLE — register / srl / srl_reg / reg_srl / reg_srl_reg / block
(* srl_style = "register" *) reg [16:0] my_srl;  // 强制寄存器，无 SRL
(* srl_style = "srl_reg" *) reg [16:0] pipeline;  // SRL + 一个输出寄存器
// XDC: set_property srl_style register [get_cells my_shifter_reg*]

// RAM_DECOMP — power / area
(* ram_decomp = "power" *) reg [DATA_W-1:0] myram [DEPTH-1:0];
// XDC: set_property ram_decomp power [get_cells myram]

// CASCADE_HEIGHT — 整数（0 或 1 = 禁用级联）
(* cascade_height = 4 *) reg [31:0] ram [(2**15)-1:0];
// 仅 UltraScale+ 和 Versal

// RW_ADDR_COLLISION — auto / yes / no（仅 RTL）
(* rw_addr_collision = "yes" *) reg [3:0] my_ram [1023:0];
```

### 时序优化

```verilog
// RETIMING_BACKWARD / RETIMING_FORWARD — 整数（0 = 关闭）
(* retiming_backward = 1 *) reg my_sig;
(* retiming_forward = 1 *) reg my_sig;
// XDC: set_property retiming_backward 1 [get_cells my_sig]
// 注意：DONT_TOUCH/MARK_DEBUG、时序异常、用户实例化的单元阻止重定时

// CRITICAL_SIG_OPT — 关键路径上的 Shannon 分解
(* CRITICAL_SIG_OPT = "true" *) reg [3:0] signal_name;
// XDC: set_property CRITICAL_SIG_OPT 1 [get_cells <registers>]
// 警告：以面积换时序（由于逻辑复制）

// MAX_FANOUT — 整数（-1 = 无复制）
(* max_fanout = 50 *) reg sig1;
// XDC: set_property MAX_FANOUT <value> [get_cells in1_int_reg]
// 推荐：仅用于层次结构内部的本地信号，而非全局高扇出
```

### 调试

```verilog
// MARK_DEBUG
(* MARK_DEBUG = "TRUE" *) wire debug_wire;
// XDC: set_property MARK_DEBUG true [get_nets -of [get_pins hier1/hier2/<flop_name>/Q]]

// ASYNC_REG — 标记 CDC 同步器链
(* ASYNC_REG = "TRUE" *) reg [2:0] sync_regs;
```

### FSM

```verilog
// FSM_ENCODING — one_hot / sequential / gray / johnson / user_encoding / none
(* fsm_encoding = "one_hot" *) reg [7:0] my_state;

// FSM_SAFE_STATE — auto_safe_state / reset_state / power_on_state / default_state
(* fsm_safe_state = "reset_state" *) reg [7:0] my_state;
```

### IO 与时钟

```verilog
// IOB — 将寄存器打包到 IO 缓冲器（仅 RTL）
(* IOB = "true" *) reg sig1;

// IO_BUFFER_TYPE — 禁用自动 IO 缓冲器（仅 RTL）
(* io_buffer_type = "none" *) input in1;

// CLOCK_BUFFER_TYPE — BUFG / BUFH / BUFIO / BUFMR / BUFR / none
(* clock_buffer_type = "none" *) input clk1;
// XDC: set_property CLOCK_BUFFER_TYPE BUFG [get_ports clk]

// GATED_CLOCK
(* gated_clock = "yes" *) input clk;
// XDC: set_property GATED_CLOCK yes [get_ports clk]
```

### 使能与复位

```verilog
// DIRECT_ENABLE — 强制信号到寄存器 CE 引脚
(* direct_enable = "yes" *) input ena3;
// XDC: set_property direct_enable yes [get_nets -of [get_ports ena3]]

// DIRECT_RESET — 强制信号到寄存器复位引脚
(* direct_reset = "yes" *) input rst3;
// XDC: set_property direct_reset yes [get_nets -of [get_ports rst3]]

// EXTRACT_ENABLE — 控制使能提取（yes/no）
(* extract_enable = "yes" *) reg my_reg;
// XDC: set_property EXTRACT_ENABLE yes [get_cells my_reg]

// EXTRACT_RESET — 控制同步复位提取（yes/no，仅同步）
(* extract_reset = "yes" *) reg my_reg;
// XDC: set_property EXTRACT_RESET yes [get_cells my_reg]
```

### DSP 折叠

```verilog
// DSP_FOLDING — 将两个 MAC 折叠到一个 DSP（仅 RTL，在模块上）
(* dsp_folding = "yes" *) module top .....

// DSP_FOLDING_FASTCLOCK — 指定快速时钟端口（仅 RTL）
(* dsp_folding_fastclock = "yes" *) input clk_fast;
```

### Verilog Case

```verilog
// FULL_CASE — 断言所有值已覆盖（仅 RTL）
(* full_case *)
case (select)
  3'b100 : sig = val1;
  3'b010 : sig = val2;
  3'b001 : sig = val3;
endcase

// PARALLEL_CASE — 构建为并行，无优先级（仅 RTL）
(* parallel_case *) case (select) ...
```

### 其他

```verilog
// BLACK_BOX — 强制模块为黑盒（仅 RTL）
(* black_box *) module test(in1, in2, clk, out1);

// TRANSLATE_OFF / ON — 从综合中排除代码
// synthesis translate_off
// ... 仅仿真代码 ...
// synthesis translate_on
```

---

## 2. RTL Linter 规则

| 规则 ID | 名称 | 描述 |
|---------|------|------|
| ASSIGN-1 | 算术溢出 | 目标精度不足以容纳结果 |
| ASSIGN-2 | 混合符号 | 操作数符号不同 |
| ASSIGN-3 | 移位器溢出 | 移位值大于结果大小 |
| ASSIGN-5 | 信号位未设置 | 一个或多个位从未被赋值 |
| ASSIGN-6 | 信号位未使用 | 一个或多个位从未被读取 |
| ASSIGN-7 | 多次赋值 | 数组位被多次赋值（多驱动器风险）|
| ASSIGN-8 | 数组大小比较 | 不同维度的数组直接比较 |
| ASSIGN-9 | IO 位未设置 | IO 端口位未被驱动 |
| ASSIGN-10 | IO 位未使用 | IO 端口位未被读取 |
| ASSIGN-11 | 混合阻塞/非阻塞 | 同一信号使用两种赋值类型 |
| ASSIGN-12 | 未连接的输入 | 模块实例有未连接的引脚 |
| QOR-1 | 不可合并的运算符 | 两个连续算术运算符无法合并 |
| INFER-1 | 推断的锁存器 | 推断出锁存器而非寄存器（通常非预期）|
| INFER-2 | 完整 case 语句 | Case 覆盖所有条件或有 default |
| INFER-3 | Case 相等（===）| Case 相等自动转换为逻辑相等（==）|
| INFER-4 | 组合循环 | 信号通过组合反馈循环赋值 |
| CLOCK-1 | 两个时钟边沿 | 模块使用同一时钟的 posedge 和 negedge |
| RESET-1 | 混合异步复位 | Always 块有多种类型的异步复位 |
| RESET-2 | 缺少异步复位 | 异步复位在敏感列表中但未指定复位逻辑 |
| RESET-3 | 同步复位驱动使能 | 无同步复位的寄存器其使能由同步复位驱动 |

---

## 3. 块级综合设置（BLOCK_SYNTH）

### 语法
```tcl
set_property BLOCK_SYNTH.<option> <value> [get_cells <instance_name>]
```

### 完整选项表

| 选项 | 类型 | 值 | 描述 |
|------|------|-----|------|
| STRATEGY | 字符串 | DEFAULT, AREA_OPTIMIZED, ALTERNATE_ROUTABILITY, PERFORMANCE_OPTIMIZED | 实例的预定义策略 |
| RETIMING | 整数 | 0/1 | 0=禁用，1=启用重定时 |
| ADDER_THRESHOLD | 整数 | 4-128 | 加法器操作数大小阈值，用于进位链推断。更高=更多 LUT，更低=更多 CARRY |
| COMPARATOR_THRESHOLD | 整数 | 4-128 | 比较器大小阈值，用于进位链推断 |
| SHREG_MIN_SIZE | 整数 | 3-32 | SRL 推断前的最小寄存器链长度。更高=更多寄存器，更低=更多 SRL |
| FSM_EXTRACTION | 字符串 | OFF/ONE_HOT/SEQUENTIAL/GRAY/JOHNSON/AUTO | 此实例的 FSM 编码 |
| LUT_COMBINING | 整数 | 0/1 | 0=禁用，1=启用 LUT 组合 |
| CONTROL_SET_THRESHOLD | 整数 | 0-128 | 控制集优化的扇出阈值 |
| MAX_LUT_INPUT | 整数 | 4-6 | 4=无 LUT5/LUT6，5=无 LUT6，6=允许所有 LUT |
| MUXF_MAPPING | 整数 | 0/1 | 0=禁用 MUXF7/F8/F9，1=启用 |
| KEEP_EQUIVALENT_REGISTER | 整数 | 0/1 | 0=合并等效寄存器，1=保留它们 |
| PRESERVE_BOUNDARY | 整数 | 任意 | 为增量综合标记层次结构（值无关）|
| LOGIC_COMPACTION | 整数 | 1 | 将 CARRY+LUT 排列到更少 SLICE（负时序影响）|
| SRL_STYLE | 字符串 | REGISTER/SRL/SRL_REG/REG_SRL/REG_SRL_REG | SRL 实现风格 |

### 示例：多个 BLOCK_SYNTH 属性
```tcl
set_property BLOCK_SYNTH.STRATEGY {ALTERNATE_ROUTABILITY} [get_cells mod_inst]
set_property BLOCK_SYNTH.KEEP_EQUIVALENT_REGISTER 1 [get_cells mod_inst]
set_property BLOCK_SYNTH.FSM_EXTRACTION {OFF} [get_cells mod_inst]

# 嵌套：不同层次的不同设置
set_property BLOCK_SYNTH.MAX_LUT_INPUT 6 [get_cells fftEngine/newlevel]
```

**重要说明：**
- 设置在**实例名称**上，而非模块/实体名称上
- BLOCK_SYNTH 硬化实例层次结构（保持完整）
- 可以在多个层次结构级别嵌套
- 仅在需要时设置——不必要的使用会降低 QoR

---

## 4. 属性放置总结

| 属性 | RTL | XDC | 备注 |
|------|-----|-----|------|
| ASYNC_REG | 是 | 是 | |
| BLACK_BOX | 是 | 否 | 仅在 Verilog 中存在 |
| CASCADE_HEIGHT | 是 | 是 | 仅 UltraScale+/Versal |
| CLOCK_BUFFER_TYPE | 是 | 是 | |
| CRITICAL_SIG_OPT | 是 | 是 | |
| DIRECT_ENABLE | 是 | 是 | XDC：使用 get_nets |
| DIRECT_RESET | 是 | 是 | XDC：使用 get_nets |
| DONT_TOUCH | 是 | 是 | 如果信号可能在 XDC 读取前被优化，必须在 RTL 中设置 |
| DSP_FOLDING | 是 | 否 | 仅在模块上 |
| DSP_FOLDING_FASTCLOCK | 是 | 否 | 仅在端口/引脚上 |
| EXTRACT_ENABLE | 是 | 是 | |
| EXTRACT_RESET | 是 | 是 | 仅同步复位 |
| FSM_ENCODING | 是 | 是 | |
| FSM_SAFE_STATE | 是 | 是 | |
| FULL_CASE | 是 | 否 | 在 case 语句上 |
| GATED_CLOCK | 是 | 是 | |
| IOB | 是 | 否 | |
| IO_BUFFER_TYPE | 是 | 否 | |
| KEEP | 是 | 否 | 仅综合，不转发到 P&R |
| KEEP_HIERARCHY | 是 | 是 | XDC：仅在实例上 |
| MARK_DEBUG | 是 | 是 | |
| MAX_FANOUT | 是 | 是 | |
| PARALLEL_CASE | 是 | 否 | 在 case 语句上 |
| RAM_DECOMP | 是 | 是 | |
| RAM_STYLE | 是 | 是 | |
| RETIMING_BACKWARD | 是 | 是 | |
| RETIMING_FORWARD | 是 | 是 | |
| ROM_STYLE | 是 | 是 | |
| RW_ADDR_COLLISION | 是 | 否 | |
| SHREG_EXTRACT | 是 | 是 | |
| SRL_STYLE | 是 | 是 | |
| TRANSLATE_OFF/ON | 是 | 否 | 基于注释 |
| USE_DSP | 是 | 是 | |

**关键规则：** 如果同一属性在 RTL 和 XDC 中设置不同值 → XDC 优先。

## 5. HDL 编码示例（UG901）

`examples/` 目录中的规范 Verilog 模板。当用户需要编码模式时读取特定文件。

| 类别 | 文件 | 描述 |
|------|------|------|
| RAM — 单口 | `rams_sp_rf.v`, `rams_sp_wf.v`, `rams_sp_nc.v`, `rams_sp_rf_rst.v` | 读优先/写优先/无变化/带复位 |
| RAM — 单口 ROM | `rams_sp_rom.v`, `rams_sp_rom_1.v` | 从 SP RAM 推断 ROM |
| RAM — 简单双口 | `simple_dual_one_clock.v`, `simple_dual_two_clocks.v` | 单/双时钟 SDP |
| RAM — 真正双口 | `rams_tdp_rf_rf.v` | 双口读优先 |
| RAM — 流水线 | `rams_pipeline.v` | 用于时序的输出流水线寄存器 |
| RAM — 初始化文件 | `rams_init_file.v`, `rams_init_file.data` | 带 $readmemb 初始化的 RAM |
| RAM — 分布式 | `rams_dist.v` | LUTRAM 推断 |
| RAM — 3D / 结构 (SV) | `rams_sp_3d.sv`, `rams_sdp_3d.sv`, `rams_tdp_3d.sv`, `rams_sp_struct.sv`, `rams_sdp_struct.sv`, `rams_tdp_struct.sv` | 多维/基于结构的 RAM |
| RAM — 非对称 | `asym_ram_sdp_read_wider.v`, `asym_ram_sdp_write_wider.v`, `asym_ram_tdp_read_first.v`, `asym_ram_tdp_write_first.v` | 不同端口宽度 |
| RAM — 字节写 | `bytewrite_ram_1b.v`, `bytewrite_tdp_ram_nc.v`, `bytewrite_tdp_ram_rf.v`, `bytewrite_tdp_ram_wf.v`, `bytewrite_tdp_ram_readfirst2.v` | 字节使能写入 |
| UltraRAM | `xilinx_ultraram_single_port_no_change.v`, `xilinx_ultraram_single_port_read_first.v`, `xilinx_ultraram_single_port_write_first.v` | UltraScale+ URAM 推断 |
| 移位寄存器 | `shift_registers_0.v`, `shift_registers_1.v`, `dynamic_shift_registers_1.v` | 静态/动态 SRL 推断 |
| DSP / 算术 | `mult_unsigned.v`, `macc.v`, `cmacc.v`, `cmult.v`, `presubmult.v`, `dynpreaddmultadd.v`, `squarediffmult.v`, `squarediffmacc.v` | 乘法器、MAC、复数乘法、预加 |
| DSP — 舍入 | `convergentRoundingEven.v`, `convergentRoundingOdd.v` | 收敛（银行家）舍入 |
| FIR 滤波器 | `sfir_even_symmetric_systolic_top.v`, `sfir_shifter.v` | 对称脉动 FIR |
| 控制逻辑 | `latches.v`, `registers_1.v`, `tristates_1.v`, `tristates_2.v`, `fsm_1.v` | 锁存器、寄存器、三态、FSM |
| 语言构造 | `functions_1.v`, `functions_constant.v`, `tasks_1.v`, `parameter_1.v`, `parameter_generate_for_1.v`, `procedure_package_1.v` | Verilog 构造 |
| 黑盒 / 特殊 | `black_box_1.v`, `top.v`, `xor_top.v`, `finish_ignored_1.v` | 黑盒、顶层包装器 |