# Vivado 编程与调试完整参考

来自 UG908（v2025.2）的完整命令语法、属性表和调试流程。

## 1. 调试核创建与连接

```tcl
# 创建 ILA 调试核（综合后网表插入）
create_debug_core <name> <type>
# type: ila（网表插入支持的唯一类型）
# 示例：
create_debug_core u_ila_0 ila

# 在现有核上创建调试端口
create_debug_port <core>/<port> <type>
# type: clk, probe, trig_in, trig_out, trig_in_ack, trig_out_ack
# 示例：
create_debug_port u_ila_0 probe    ;# 创建下一个顺序探针（probe1, probe2, ...）

# 设置端口宽度
set_property port_width <N> [get_debug_ports <core>/<port>]
# 示例：
set_property port_width 8 [get_debug_ports u_ila_0/probe0]

# 将调试端口连接到设计网络
connect_debug_port <core>/<port> [get_nets [list <nets>]]
# 示例：
connect_debug_port u_ila_0/probe0 [get_nets [list {data[0]} {data[1]} {data[2]} {data[3]}]]

# 将调试核插入网表
implement_debug_core

# 报告当前调试核配置
report_debug_core

# 写入探针映射文件到硬件管理器
write_debug_probes <filename>.ltx
# 示例：
write_debug_probes design.ltx

# 标记网络用于调试（综合后设计）
set_property mark_debug true [get_net <net_pattern>]
# 示例：
set_property mark_debug true [get_nets {counter[*]}]

# 调试核更改后保存约束
save_constraints
```

## 2. ILA 调试核属性完整表

| 属性 | 描述 | 值 | 默认值 |
|------|------|-----|--------|
| C_DATA_DEPTH | ILA 核存储的最大数据样本数。增加此值消耗更多 block RAM 并可能影响设计性能。 | 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072 | 1024 |
| C_TRIGIN_EN | 启用 ILA 核的 TRIG_IN 和 TRIG_IN_ACK 端口。必须使用高级网表更改命令将这些端口连接到设计网络。 | true, false | false |
| C_TRIGOUT_EN | 启用 ILA 核的 TRIG_OUT 和 TRIG_OUT_ACK 端口。必须使用高级网表更改命令将这些端口连接到设计网络。 | true, false | false |
| C_ADV_TRIGGER | 启用 ILA 核的高级触发模式，提供基于状态机的触发。 | true, false | false |
| C_MEMORY_TYPE | 选择存储器原语（仅 Versal）。针对高 Block RAM 利用率的设计，使用 UltraRAM 可能有用。 | 0 (BRAM), 1 (URAM) | 0 (BRAM) |
| C_INPUT_PIPE_STAGES | 在 PROBE 输入上启用额外级数的管道阶段（触发器寄存器）。通过允许 Vivado 工具将 ILA 核放置在远离关键区域的位置来改善时序。 | 0, 1, 2, 3, 4, 5, 6 | 0 |
| C_EN_STRG_QUAL | 启用 ILA 核的基本捕获控制模式，允许基于限定符条件选择性地存储数据。 | true, false | false |
| C_ALL_PROBE_SAME_MU | 启用所有 PROBE 输入具有相同数量的比较器（匹配单元）。此属性必须始终设置为 true。 | true, false（不推荐）| true |
| C_ALL_PROBE_SAME_MU_CNT | 每个 PROBE 输入的比较器（匹配单元）数量。所需数量取决于 C_ADV_TRIGGER 和 C_EN_STRG_QUAL 设置。 | 1-16 | 1 |

### 匹配单元计数规则

| C_ADV_TRIGGER | C_EN_STRG_QUAL | 允许的 C_ALL_PROBE_SAME_MU_CNT |
|---------------|----------------|----------------------------------|
| false | false | 1 到 16 |
| false | true | 2 到 16 |
| true | false | 1 到 16 |
| true | true | 2 到 16 |

## 3. 硬件管理器命令

### hw_manager 命令
```tcl
open_hw_manager                              ;# 打开硬件管理器
close_hw_manager                             ;# 关闭硬件管理器
```

### hw_server 命令
```tcl
connect_hw_server -url <host>:<port>         ;# 连接到硬件服务器
# 示例：
connect_hw_server -url localhost:3121        ;# 默认端口是 3121

current_hw_server                            ;# 获取或设置当前硬件服务器
get_hw_servers                               ;# 获取硬件服务器名称列表
disconnect_hw_server <server>                ;# 关闭到硬件服务器的连接
# 示例：
disconnect_hw_server localhost

refresh_hw_server                            ;# 刷新到硬件服务器的连接
```

### hw_target 命令
```tcl
get_hw_targets                               ;# 获取硬件目标列表
# 带过滤的示例：
get_hw_targets */xilinx_tcf/Digilent/210203339395A

current_hw_target [get_hw_targets <pattern>] ;# 设置当前硬件目标
open_hw_target                               ;# 打开到当前硬件目标的连接
close_hw_target                              ;# 关闭当前硬件目标
# 带特定目标的示例：
close_hw_target {localhost/xilinx_tcf/Digilent/210203339395A}

refresh_hw_target                            ;# 刷新硬件目标

# 在目标上设置 JTAG 时钟频率
set_property PARAM.FREQUENCY <freq_hz> [get_hw_targets <pattern>]
# 示例：
set_property PARAM.FREQUENCY 250000 [get_hw_targets */xilinx_tcf/Digilent/*]
```

### hw_device 命令
```tcl
get_hw_devices                               ;# 获取硬件设备列表
# 示例：
get_hw_devices xc7k325t_1

current_hw_device [get_hw_devices <name>]    ;# 设置当前硬件设备

# 编程设备
program_hw_devices [get_hw_devices <name>]
# 示例：
program_hw_devices [lindex [get_hw_devices] 0]

# 刷新设备状态（重新读取寄存器、DONE 引脚等）
refresh_hw_device [get_hw_devices <name>]
# 带选项：
refresh_hw_device -update_hw_probes false [lindex [get_hw_devices] 0]

# 编程后启动 Versal 设备
boot_hw_device [get_hw_devices <name>]
# 示例：
boot_hw_device [get_hw_devices xcvm1802_1]
```

### 硬件管理器 Tcl 对象层次结构

| Tcl 对象 | 描述 |
|----------|------|
| hw_server | 引用硬件服务器的对象。可以有一个或多个 hw_target 对象。 |
| hw_target | 引用 JTAG 线缆或板的对象。可以有一个或多个 hw_device 对象。 |
| hw_device | 引用 JTAG 链中的设备（FPGA 或自适应 SoC）。 |
| hw_ila | 引用设备中的 ILA 核。有一个 hw_ila_data 和一个或多个 hw_probe 对象。 |
| hw_ila_data | 从 ILA 调试核上传的数据的引用。 |
| hw_probe | ILA 调试核的探针输入的引用。 |
| hw_vio | 设备中 VIO 核的引用。 |

## 4. ILA 硬件操作

```tcl
# 获取当前设备上 ILA 核列表
get_hw_ilas
# 带过滤的示例：
get_hw_ilas -of_objects [get_hw_devices xc7k325t_0] -filter {CELL_NAME=~"u_ila_0"}

# 获取/设置当前 ILA
current_hw_ila [get_hw_ilas hw_ila_1]

# 重置 ILA 控制属性到默认值
reset_hw_ila [get_hw_ilas hw_ila_1]

# 设置触发条件
set_property CONTROL.TRIGGER_POSITION 512 [get_hw_ilas hw_ila_1]
set_property COMPARE_VALUE.0 eq4'b0000 [get_hw_probes counter]

# 武装 ILA 触发
run_hw_ila [get_hw_ilas hw_ila_1]
# 带触发设置文件（启动时触发）：
run_hw_ila -file ila_trig.tas [get_hw_ilas hw_ila_1]

# 等待所有数据已捕获
wait_on_hw_ila [get_hw_ilas hw_ila_1]
# 带超时（毫秒）：
wait_on_hw_ila -timeout 5000 [get_hw_ilas hw_ila_1]

# 从 ILA 核上传捕获的数据
current_hw_ila_data [upload_hw_ila_data hw_ila_1]
upload_hw_ila_data [get_hw_ilas hw_ila_1]

# 在波形查看器中显示 ILA 数据
display_hw_ila_data

# 将捕获的 ILA 数据写入文件
write_hw_ila_data <filename> [current_hw_ila_data]
# 示例：
write_hw_ila_data my_capture.ila [current_hw_ila_data]

# 从文件读取先前保存的 ILA 数据
read_hw_ila_data <filename>
# 示例：
read_hw_ila_data my_capture.ila

# 列出探针的数据样本
list_hw_samples [get_hw_probes counter -of_objects [get_hw_ilas hw_ila_1]]

# 将触发设置应用到实现设计（启动时触发）
apply_hw_ila_trigger ila_trig.tas
```

### ILA 触发和捕获 Tcl 脚本示例
```tcl
# 连接和编程
connect_hw_server -url localhost:3121
current_hw_target [get_hw_targets */xilinx_tcf/Digilent/12345]
open_hw_target
current_hw_device [lindex [get_hw_devices] 0]
set_property PROGRAM.FILE {C:/design.bit} [lindex [get_hw_devices] 0]
set_property PROBES.FILE {C:/design.ltx} [lindex [get_hw_devices] 0]
program_hw_devices [lindex [get_hw_devices] 0]
refresh_hw_device [lindex [get_hw_devices] 0]

# 设置 ILA 核触发位置和探针比较值
set_property CONTROL.TRIGGER_POSITION 512 [get_hw_ilas hw_ila_1]
set_property COMPARE_VALUE.0 eq4'b0000 [get_hw_probes counter]

# 武装 ILA 触发并等待其完成捕获数据
run_hw_ila hw_ila_1
wait_on_hw_ila hw_ila_1

# 上传捕获的 ILA 数据，显示它，并写入文件
current_hw_ila_data [upload_hw_ila_data hw_ila_1]
display_hw_ila_data [current_hw_ila_data]
write_hw_ila_data my_hw_ila_data [current_hw_ila_data]
```

## 5. VIO 硬件操作

```tcl
# 获取 VIO 核列表
get_hw_vios
# 示例：
get_hw_vios -of_objects [get_hw_devices xc7k325t_0]

# 刷新 VIO 核（从硬件读取输入值）
refresh_hw_vio [get_hw_vios {hw_vio_1}]
# 刷新并从硬件更新输出值：
refresh_hw_vio -update_output_values 1 [get_hw_vios {hw_vio_1}]

# 读取 VIO 输入探针值
get_property INPUT_VALUE [get_hw_probes BUTTON_IBUF]
# 带 -of_objects 的示例：
get_property INPUT_VALUE [get_hw_probes vio_probe_in -of_objects [get_hw_vios hw_vio_1]]

# 设置 VIO 输出探针值
set_property OUTPUT_VALUE 1 [get_hw_probes vio_probe_out -of_objects [get_hw_vios hw_vio_1]]
# 带二进制值的示例：
set_property OUTPUT_VALUE 11111 [get_hw_probes vio_slice5_fb_2]

# 将输出值提交到 VIO 硬件
commit_hw_vio [get_hw_vios {hw_vio_1}]
# 仅提交特定探针：
commit_hw_vio [get_hw_probes {vio_slice5_fb_2}]

# 重置 VIO 输入活动指示器
reset_hw_vio_activity [get_hw_vios {hw_vio_1}]

# 将 VIO 输出探针重置为初始值
reset_hw_vio_outputs [get_hw_vios {hw_vio_1}]

# 设置 VIO 刷新率（毫秒，0 = 停止自动刷新）
set_property CORE_REFRESH_RATE_MS 1000 [get_hw_vios hw_vio_1]

# 设置输入/输出探针进制
set_property INPUT_VALUE_RADIX HEX [get_hw_probes BUTTON_IBUF]
set_property OUTPUT_VALUE_RADIX HEX [get_hw_probes vio_slice5_fb_2]

# 设置活动持久性
set_property ACTIVITY_PERSISTENCE LONG [get_hw_probes BUTTON_IBUF]
```

### VIO 核状态值

| VIO 状态 | 描述 | 所需用户操作 |
|----------|------|---------------|
| OK - Outputs Reset | 输出与 Vivado IDE 同步且处于初始/复位状态 | 无 |
| OK | 输出与 Vivado IDE 同步，非初始状态 | 无 |
| Outputs out-of-sync | 输出与 Vivado IDE 不同步 | commit_hw_vio 或 refresh_hw_vio -update_output_values 1 |

## 6. JTAG-to-AXI Master 操作

```tcl
# 获取 JTAG-to-AXI 核列表
get_hw_axis
# 示例：
get_hw_axis hw_axi_1

# 重置 JTAG-to-AXI Master 核（首次使用前必需）
reset_hw_axis [get_hw_axis hw_axi_1]

# 创建读事务
create_hw_axi_txn <name> [get_hw_axis hw_axi_1] -type READ -address <addr> -len <burst_len>
# 示例：从地址 0 读取 4 字突发
create_hw_axi_txn read_txn [get_hw_axis hw_axi_1] -type READ -address 00000000 -len 4

# 创建写事务
create_hw_axi_txn <name> [get_hw_axis hw_axi_1] -type WRITE -address <addr> -len <burst_len> -data <data>
# 示例：向地址 0 写入 4 字突发
create_hw_axi_txn write_txn [get_hw_axis hw_axi_1] -type WRITE \
    -address 00000000 -len 4 -data {11111111_22222222_33333333_44444444}
# 注意：-data 方向是 LSB 在左（地址 0）MSB 在右（地址 3）

# 运行事务
run_hw_axis [get_hw_axis_txns <name>]
# 示例：
run_hw_axis [get_hw_axis_txns read_txn]
# 排队模式（最多 16 个读写事务，背靠背）：
run_hw_axis -queue [get_hw_axis_txns write_txn]

# 报告事务结果
report_hw_axis_txn [get_hw_axis_txns read_txn]

# 获取事务数据属性
get_property DATA [get_hw_axis_txns read_txn]

# 删除事务
delete_hw_axis_txn [get_hw_axis_txns read_txn]

# 刷新 AXI 对象状态
refresh_hw_axis [get_hw_axis hw_axi_1]
```

### AXI 事务属性

| 属性 | 类型 | 描述 |
|------|------|------|
| CMD.ADDR | 字符串 | 起始地址（十六进制）|
| CMD.BURST | 枚举 | 突发类型：INCR（默认）|
| CMD.CACHE | 整数 | 缓存设置（默认：3）|
| CMD.ID | 整数 | 事务 ID（默认：0）|
| CMD.LEN | 整数 | 突发长度（字）|
| CMD.SIZE | 枚举 | 数据大小：32 或 64 位 |
| DATA | 字符串 | 读/写数据（十六进制）|
| TYPE | 枚举 | READ 或 WRITE |

### 注意
Versal 自适应 SoC 器件不支持 JTAG-to-AXI Master。请改用内置的 CIPS AXI Master 和调试数据包控制器（DPC）。

## 7. JTAG 低级操作

```tcl
# 运行 TCK 时钟周期
runtest_hw_jtag -tck <count> [get_hw_devices <name>]
# 示例：运行 100 个 TCK 周期
runtest_hw_jtag -tck 100 [get_hw_devices xc7k325t_0]

# 扫描数据寄存器（DR）
scan_dr_hw_jtag <length> -tdi <data> [get_hw_devices <name>]
# 示例：
scan_dr_hw_jtag 32 -tdi 00000000 [get_hw_devices xc7k325t_0]

# 扫描指令寄存器（IR）
scan_ir_hw_jtag <length> -tdi <data> [get_hw_devices <name>]
# 示例：
scan_ir_hw_jtag 6 -tdi 09 [get_hw_devices xc7k325t_0]

# 将 JTAG 状态机移动到指定状态
run_state_hw_jtag <state> [get_hw_devices <name>]
# 状态：RESET, IDLE, DRSELECT, DRCAPTURE, DRSHIFT, DREXIT1, DRPAUSE,
#       DREXIT2, DRUPDATE, IRSELECT, IRCAPTURE, IRSHIFT, IREXIT1,
#       IRPAUSE, IREXIT2, IRUPDATE
```

## 8. mark_debug 语法参考

### Vivado 综合 - Verilog
```verilog
(* mark_debug = "true" *) wire [7:0] char_fifo_dout;
(* mark_debug = "true" *) reg [3:0] counter;
```

### Vivado 综合 - VHDL
```vhdl
attribute mark_debug : string;
attribute mark_debug of char_fifo_dout : signal is "true";
```

### Synplify - VHDL
```vhdl
attribute syn_keep : boolean;
attribute mark_debug : string;
attribute syn_keep of char_fifo_dout : signal is true;
attribute mark_debug of char_fifo_dout : signal is "true";
```

### Synplify - Verilog
```verilog
(* syn_keep = "true", mark_debug = "true" *) wire [7:0] char_fifo_dout;
```

### Synplify - SDC
```
define_attribute {n:char_fifo_din[*]} {mark_debug} {"true"}
define_attribute {n:char_fifo_din[*]} {syn_keep} {"true"}
```

### Precision - VHDL
```vhdl
attribute mark_debug : string;
attribute mark_debug of char_fifo_dout : signal is "true";
```

### Precision - Verilog
```verilog
(* mark_debug = "true" *) wire [7:0] char_fifo_dout;
```

### Tcl（综合后）
```tcl
# 在打开的综合设计中标记网络
set_property mark_debug true [get_nets {counter[*]}]
set_property mark_debug true [get_nets data_valid]
```

## 9. config_flows -mark_debug 选项

```tcl
# 默认：不优化 MARK_DEBUG 网络（保持通过综合和实现）
config_flows -mark_debug enable

# 允许综合和实现自由优化 MARK_DEBUG 网络
config_flows -mark_debug disable

# 综合保持 MARK_DEBUG 网络，但实现可以优化它们
config_flows -mark_debug synthesis_only
```

| 选项 | 综合行为 | 实现行为 |
|------|----------|----------|
| enable（默认）| 保留 MARK_DEBUG 网络 | 保留 MARK_DEBUG 网络 |
| disable | 可以优化 MARK_DEBUG 网络 | 可以优化 MARK_DEBUG 网络 |
| synthesis_only | 保留 MARK_DEBUG 网络 | 可以优化 MARK_DEBUG 网络 |

## 10. 网表插入 Tcl 流程（设置调试向导等效）

```tcl
# 1. 打开综合设计
open_run synth_1

# 2. 标记网络用于调试
set_property mark_debug true [get_nets {data[*]}]
set_property mark_debug true [get_nets enable]

# 3. 创建 ILA 核
create_debug_core u_ila_0 ila

# 4. 设置 ILA 核属性
set_property C_DATA_DEPTH 1024 [get_debug_cores u_ila_0]
set_property C_TRIGIN_EN false [get_debug_cores u_ila_0]
set_property C_TRIGOUT_EN false [get_debug_cores u_ila_0]
set_property C_ADV_TRIGGER false [get_debug_cores u_ila_0]
set_property C_INPUT_PIPE_STAGES 0 [get_debug_cores u_ila_0]
set_property C_EN_STRG_QUAL false [get_debug_cores u_ila_0]
set_property ALL_PROBE_SAME_MU true [get_debug_cores u_ila_0]
set_property ALL_PROBE_SAME_MU_CNT 1 [get_debug_cores u_ila_0]

# 5. 连接时钟端口（自动创建为 u_ila_0/clk）
set_property port_width 1 [get_debug_ports u_ila_0/clk]
connect_debug_port u_ila_0/clk [get_nets [list clk]]

# 6. 连接 probe0（随核自动创建）
set_property port_width 8 [get_debug_ports u_ila_0/probe0]
connect_debug_port u_ila_0/probe0 [get_nets [list \
    {data[0]} {data[1]} {data[2]} {data[3]} \
    {data[4]} {data[5]} {data[6]} {data[7]}]]

# 7. 根据需要创建额外探针
create_debug_port u_ila_0 probe
set_property port_width 1 [get_debug_ports u_ila_0/probe1]
connect_debug_port u_ila_0/probe1 [get_nets [list enable]]

# 8. 保存约束并实现
save_constraints
implement_debug_core

# 9. 写入探针文件到硬件管理器
write_debug_probes design.ltx
```

## 11. 硬件编程流程

### 7 Series / UltraScale / UltraScale+ FPGA
```tcl
open_hw_manager
connect_hw_server -url localhost:3121
current_hw_target [get_hw_targets */xilinx_tcf/Digilent/*]
open_hw_target

# 设置编程文件
set_property PROGRAM.FILE {design.bit} [get_hw_devices xc7k325t_0]
set_property PROBES.FILE {design.ltx} [get_hw_devices xc7k325t_0]

# 编程设备
program_hw_devices [get_hw_devices xc7k325t_0]

# 验证 DONE 状态
get_property REGISTER.IR.BIT5_DONE [lindex [get_hw_devices] 0]

# 刷新以检测调试核
refresh_hw_device [get_hw_devices xc7k325t_0]
```

### Versal 自适应 SoC
```tcl
open_hw_manager
connect_hw_server -url localhost:3121
open_hw_target

# 使用 PDI 文件编程
set_property PROGRAM.FILE {design.pdi} [get_hw_devices xcvm1802_1]
program_hw_devices [get_hw_devices xcvm1802_1]

# 启动 Versal 设备
boot_hw_device [get_hw_devices xcvm1802_1]

# 验证 DONE 状态（Versal 使用不同寄存器）
get_property REGISTER.JTAG_STATUS.BIT[34]_DONE [lindex [get_hw_devices] 1]
```

### 自动连接快捷方式
```tcl
open_hw_manager
connect_hw_server
open_hw_target
```

## 12. SVF 编程命令

### 创建和写入 SVF 文件
```tcl
# 1. 打开硬件管理器并连接
open_hw_manager
connect_hw_server

# 2. 创建 SVF 目标
create_hw_target my_svf_target
open_hw_target [get_hw_targets *my_svf_target]

# 3. 首先创建设备链（任何编程前所有设备）
set device0 [create_hw_device -part xcku9p]
set device1 [create_hw_device -part xcvu095]

# 4. 编程设备
set_property PROGRAM.FILE {my_xcku9p.bit} $device0
program_hw_devices $device0
set_property PROGRAM.FILE {my_xcvu095.bit} $device1
program_hw_devices $device1

# 5. 写入 SVF 文件
write_hw_svf my_output.svf

# 6. 关闭目标
close_hw_target
```

### 添加用户定义的设备到 SVF 链
```tcl
open_hw_target [current_hw_target]
create_hw_device -idcode 01234567 -irlength 8 -mask ffffffff -part my_part
```

### 执行 SVF 文件
```tcl
# 在实时硬件目标上执行（必须打开）
execute_hw_svf my_file.svf
# 详细模式：
execute_hw_svf -verbose my_file.svf
```

### SVF 目标管理
```tcl
# 列出 SVF 目标
get_hw_targets -filter {IS_SVF}

# 检查目标是否为 SVF
get_property IS_SVF [get_hw_targets -regexp .*my_svf_target]

# 删除 SVF 目标（也删除所有关联设备）
delete_hw_target [get_hw_targets -regexp .*my_svf_target]

# 报告目标详情
report_hw_targets
```

注意：SVF 编程在 AMD Versal 器件上不支持。

## 13. 调试 Hub 时钟配置

### 非 Versal：降低调试 Hub 时钟频率
```tcl
# 设置调试 Hub 上的输入时钟频率（Hz）
set_property C_CLK_INPUT_FREQ_HZ 200000000 [get_debug_cores dbg_hub]

# 启用内部时钟分频器（插入 MMCM 以实现 ~100 MHz）
set_property C_ENABLE_CLK_DIVIDER true [get_debug_cores dbg_hub]

# 注意：这些在综合后但实现前运行
# AMD 建议调试 Hub 时钟频率约 100 MHz 或更低
```

### 更改调试 Hub 时钟源
```tcl
# 将不同时钟网络连接到调试 Hub
connect_debug_port dbg_hub/clk [get_nets <clock_net_name>]
# 注意：综合后，实现前运行
```

### 硬件目标 JTAG 频率
```tcl
# 设置连接到目标的 JTAG 时钟频率（Hz）
set_property PARAM.FREQUENCY 250000 [get_hw_targets */xilinx_tcf/Digilent/*]

# 默认频率：
#   Digilent 线缆： 15 MHz (15000000)
#   USB 线缆：        6 MHz (6000000)
```

### 确定用户扫描链设置
```tcl
# 在实现的设计中：
get_property C_USER_SCAN_CHAIN [get_debug_cores dbg_hub]

# 在硬件管理器中更改 BSCAN 用户掩码（位掩码值）：
# 在 hw_device BSCAN_SWITCH_USER_MASK 属性上设置

# 或者在 hw_server 启动时指定：
# hw_server -e 'set bscan-switch-user-mask <user-bit-mask>'

# 对于旧设计（2016.3 之前），在用户扫描链 2 或 4 上检测调试 Hub：
# hw_server -e 'set xsdb-user-bscan <C_USER_SCAN_CHAIN scan_chain_number>'
```

## 14. 调试时钟要求表

| 调试阶段 | JTAG 时钟 | 调试 Hub 时钟 | 调试核时钟 |
|----------|-----------|----------------|------------|
| 连接到目标 | 稳定（不暂停/停止）| N/A | N/A |
| 编程 | 稳定 | N/A | N/A |
| 调试核发现 | 稳定 | 稳定 | N/A |
| 调试核测量 | 稳定 | 稳定 | 稳定 |

### 关键规则
- JTAG 时钟必须比调试 Hub 时钟慢至少 2.5 倍。
- 调试 Hub 时钟必须是自由运行且稳定的，由正确约束的时钟驱动器驱动。
- 如果时钟来自 MMCM/PLL，确保 LOCKED 信号在任何调试核测量之前为高。
- 假设调试核时钟与调试 Hub 时钟不同。
- 调试核测量阶段包括对调试核执行任何属性 `get` 或 `set` 的步骤。
- Versal 调试核使用基于 AXI 的连接，不受 BSCAN 时钟指南约束。

## 15. 常见错误消息

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| "在用户扫描链 1 或 3 处未检测到调试 Hub 核" | 调试 Hub 时钟未运行、不稳定或错误扫描链 | 1) 确保 dbg_hub 核上的自由运行时钟活跃。2) 手动启动 hw_server 使用 `-e 'set xsdb-user-bscan <C_USER_SCAN_CHAIN scan_chain_number>'` 在用户扫描链 2 或 4 上检测。3) 检查：`get_property C_USER_SCAN_CHAIN [get_debug_cores dbg_hub]` |
| "无法识别的调试核（从机类型 = 17）" | 调试核时钟不活跃、不稳定或未满足时序 | 1) 确保连接到调试核和/或调试 Hub 的时钟干净且自由运行。2) 确保时钟满足所有时序约束。3) 确保连接到调试核/Hub 的时钟比 JTAG 时钟频率快。 |
| "比特流分配不正确" | 比特流针对不同 FPGA 或自适应 SoC 生成 | 指定与目标器件型号匹配的正确比特流文件。 |
| "[Chipscope 16-336] 未能为调试从机找到或创建 Hub 核" | 设计中存在 Debug Bridge IP 阻止调试 Hub 插入 | 确保设计至少有一个处于 BSCAN-to-Debug Hub 模式的 Debug Bridge IP，或移除处于主/开关模式的调试桥接核。 |

### 故障排除检查清单
```tcl
# 1. 验证设备已编程（检查 DONE 引脚）
get_property REGISTER.IR.BIT5_DONE [lindex [get_hw_devices] 0]

# 2. 如果连接失败则降低 JTAG 频率
set_property PARAM.FREQUENCY 250000 [get_hw_targets */xilinx_tcf/Digilent/*]

# 3. 验证调试 Hub 扫描链
get_property C_USER_SCAN_CHAIN [get_debug_cores dbg_hub]

# 4. 检查编程设备上的 BSCAN 开关用户掩码
get_property BSCAN_SWITCH_USER_MASK [get_hw_devices xc7k325t_0]

# 5. 对于 JTAG 链中 >32 个设备，启动 hw_server 使用：
# hw_server -e 'set max-jtag-devices 64'

# 6. 对于 IR 长度 > 64 位：
# hw_server -e 'set max-ir-length 93'
```

### hw_server 命令行选项

| 选项 | 描述 | 默认值 |
|------|------|--------|
| `-e 'set max-jtag-devices <N>'` | JTAG 链中的最大设备数 | 32 |
| `-e 'set max-ir-length <N>'` | 最大指令寄存器长度 | 64 |
| `-e 'set xsdb-user-bscan <N>'` | 调试 Hub 的用户扫描链号 | 1 |
| `-e 'set bscan-switch-user-mask <mask>'` | BSCAN 用户开关位掩码 | 自动检测 |
| `--init=<script.txt>` | 初始化脚本文件 | 无 |

### SmartLynq 默认端口

| 默认端口 | 描述 | config.ini 设置 |
|----------|------|-------------------|
| 80 | TCF over HTTP | `set http-port <port>` |
| 3121 | TCF | `set tcf-port <port>` |
| 10200 | 底层 JTAG 访问通过 XVC | `set xvc-port <port>` |
| 3000-3005 | GNU 调试器端口（Arm/MicroBlaze）| `set gdb-port <base port>` |