# Vivado TCL 完整命令参考

摘自 UG835（TCL 命令参考）和 UG892（设计流程概述），v2025.2。

## 1. 执行模式

### 批处理模式（推荐用于自动化）
```
vivado -mode batch -source <script.tcl>
vivado -mode batch -source script.tcl -tclargs "FPGA=I15-2"
```
Vivado 在脚本完成后退出。日志文件 `vivado.jou` 记录所有命令。

### TCL Shell 模式（交互式）
```
vivado -mode tcl
```

### 关键文件
- `vivado.log` — 完整会话日志
- `vivado.jou` — 仅记录 TCL 命令的日志（可重用为脚本）
- `Vivado_init.tcl` — 用户初始化脚本（在安装目录和 `$HOME/.Xilinx/Vivado/<version>/` 中搜索）

---

## 2. 两种流程模式 — 命令不可互换

### 工程模式
Vivado 自动管理文件、运行、状态和报告。使用封装命令。

| 阶段 | TCL 命令 |
|------|----------|
| 创建项目 | `create_project <name> <dir> -part <part>` |
| 添加源文件 | `add_files`、`import_files`、`set_property` |
| 设置文件集属性 | `set_property library <lib> [get_files ...]` |
| 启动综合 | `launch_runs synth_1` |
| 等待完成 | `wait_on_run synth_1` |
| 打开综合结果 | `open_run synth_1 -name netlist_1` |
| 综合后的报告 | `report_timing_summary`、`report_power` |
| 启动实现+比特流 | `launch_runs impl_1 -to_step write_bitstream` |
| 等待实现 | `wait_on_run impl_1` |
| 打开实现结果 | `open_run impl_1` |
| GUI | `start_gui` / `stop_gui` |
| 关闭 | `close_design`、`close_project` |

### 非工程模式
用户完全控制。每个步骤都是明确的 TCL 命令。没有项目基础设施。

| 阶段 | TCL 命令 |
|------|----------|
| 读取源文件 | `read_verilog`、`read_vhdl`、`read_edif`、`read_ip`、`read_bd`、`read_xdc` |
| 设置参数 | `set_param`、`set_property` |
| 连接设计 | `link_design`（如果使用网表源） |
| 综合 | `synth_design -top <top> -part <part>` |
| 保存检查点 | `write_checkpoint -force <file>.dcp` |
| 优化 | `opt_design` |
| 功耗优化 | `power_opt_design`（可选） |
| 布局 | `place_design` |
| 物理优化 | `phys_opt_design`（可选） |
| 布线 | `route_design` |
| 报告 | `report_timing_summary`、`report_utilization`、`report_power`、`report_drc` 等 |
| 写入输出 | `write_bitstream`、`write_verilog`、`write_xdc`、`write_checkpoint` |
| 读取检查点 | `read_checkpoint <file>.dcp` / `open_checkpoint <file>.dcp` |

**关键规则**：禁止混合使用特定模式的命令。在工程模式下，禁止使用 `synth_design`、`opt_design`、`place_design`、`route_design`。在非工程模式下，禁止使用 `add_files`、`import_files`、`launch_runs`。

---

## 3. TCL 命令分类（48 个分类，约 700+ 命令）

### 核心设计流程
- **工程**：`create_project`、`open_project`、`close_project`、`add_files`、`import_files`、`launch_runs`、`wait_on_run`、`open_run`、`create_run`、`current_run`、`set_property`、`get_property`、`get_files`、`get_runs`、`save_project_as`、`archive_project`、`close_design`、`current_project`、`reset_project`、`update_design`
- **工具**（非工程流程）：`synth_design`、`opt_design`、`place_design`、`place_design_advanced`、`phys_opt_design`、`route_design`、`link_design`、`iphys_opt_design`、`config_linter`、`finalize_eco`、`update_clock_routing`
- **文件IO**（读/写）：`read_verilog`、`read_vhdl`、`read_edif`、`read_ip`、`read_xdc`、`read_bd`、`read_checkpoint`、`read_mem`、`read_csv`、`read_saif`、`write_bitstream`、`write_checkpoint`、`write_verilog`、`write_vhdl`、`write_edif`、`write_xdc`、`write_sdf`、`write_mem_info`、`write_csv`、`write_schematic`、`write_debug_probes`、`write_hw_platform`、`generate_pblock`、`generate_base_platform`、`encrypt`、`decrypt_bitstream`

### 时序与约束（SDC/XDC）
- **SDC**：`create_clock`、`create_generated_clock`、`set_clock_groups`、`set_clock_latency`、`set_clock_uncertainty`、`set_input_delay`、`set_output_delay`、`set_false_path`、`set_multicycle_path`、`set_max_delay`、`set_min_delay`、`set_case_analysis`、`set_clock_sense`、`set_disable_timing`、`set_data_check`、`group_path`、`set_logic_dc/one/zero`、`set_load`、`set_operating_conditions`、`all_clocks`、`all_inputs`、`all_outputs`、`all_registers`、`current_design`、`current_instance`、`get_cells`、`get_nets`、`get_pins`、`get_ports`、`get_clocks`、`get_generated_clocks`
- **时序报告**：`report_timing`、`report_timing_summary`、`report_clock_networks`、`report_clock_interaction`、`report_clock_utilization`、`report_clocks`、`report_config_timing`、`report_constant_paths`、`report_bus_skew`、`report_pulse_width`、`report_datasheet`、`report_disable_timing`、`report_exceptions`、`report_high_fanout_nets`、`check_timing`、`config_timing_analysis`、`config_timing_corners`、`create_slack_histogram`、`delete_timing_results`、`get_timing_arcs`、`get_timing_paths`、`reset_timing`、`update_timing`、`set_delay_model`
- **XDC**（SDC 的超集 + Xilinx 扩展）：`create_pblock`、`add_cells_to_pblock`、`resize_pblock`、`create_macro`、`update_macro`、`create_property`、`set_property`、`create_debug_core`、`create_debug_port`、`connect_debug_port`、`create_power_rail`、`create_noc_connection/interface`

### IP 与块设计（IPFlow + IPIntegrator）
- **IPFlow**：`create_ip`、`copy_ip`、`convert_ips`、`config_ip_cache`、`create_ip_run`、`generate_target`、`synth_ip`、`upgrade_ip`、`validate_ip`、`import_ip`、`read_ip`、`report_ip_status`、`update_ip_catalog`、`get_ips`、`get_ipdefs`、`write_ip_tcl`、`open_example_project`、`reset_target`、`update_module_reference`
- **IPIntegrator**：`create_bd_design`、`open_bd_design`、`close_bd_design`、`save_bd_design`、`validate_bd_design`、`create_bd_cell`、`create_bd_port`、`create_bd_pin`、`create_bd_net`、`create_bd_intf_port`、`create_bd_intf_pin`、`connect_bd_net`、`connect_bd_intf_net`、`disconnect_bd_net`、`disconnect_bd_intf_net`、`apply_bd_automation`、`assign_bd_address`、`get_bd_cells`、`get_bd_pins`、`get_bd_ports`、`get_bd_nets`、`get_bd_intf_ports`、`get_bd_intf_nets`、`get_bd_designs`、`get_bd_addr_segs`、`get_bd_addr_spaces`、`current_bd_design`、`current_bd_instance`、`regenerate_bd_layout`、`write_bd_tcl`、`make_bd_intf_pins_external`、`make_bd_pins_external`、`group_bd_cells`、`export_as_example_design`

### 仿真
- `launch_simulation`、`xsim`、`run`、`restart`、`step`、`stop`、`add_force`、`remove_forces`、`add_wave`、`add_bp`、`remove_bps`、`add_condition`、`remove_conditions`、`log_wave`、`log_vcd`、`log_saif`、`open_vcd`、`close_vcd`、`start_vcd`、`stop_vcd`、`open_saif`、`close_saif`、`open_wave_database`、`get_objects`、`get_scopes`、`get_value`、`set_value`、`report_values`、`report_bps`、`report_conditions`、`current_sim`、`current_time`、`current_scope`、`current_frame`、`create_wave_config`、`create_fileset`、`create_testbench`、`export_simulation`、`export_ip_user_files`、`compile_simlib`、`config_compile_simlib`、`get_simulators`、`report_sim_env`、`report_simlib_info`、`describe`

### 硬件与编程
- **硬件管理器**：`open_hw_manager`、`close_hw_manager`、`connect_hw_server`、`disconnect_hw_server`、`get_hw_servers`、`get_hw_targets`、`open_hw_target`、`close_hw_target`、`current_hw_server`、`current_hw_target`、`current_hw_device`、`get_hw_devices`、`program_hw_devices`、`refresh_hw_device`、`refresh_hw_server`、`refresh_hw_target`、`boot_hw_device`
- **比特流/ILA/VIO**：`create_hw_bitstream`、`delete_hw_bitstream`、`create_hw_probe`、`delete_hw_probe`、`get_hw_probes`、`get_hw_ilas`、`current_hw_ila`、`current_hw_ila_data`、`run_hw_ila`、`display_hw_ila_data`、`read_hw_ila_data`、`upload_hw_ila_data`、`wait_on_hw_ila`、`get_hw_vios`、`refresh_hw_vio`、`commit_hw_vio`、`reset_hw_vio_activity`、`get_hw_sio_commons/gts/iberts/links/scans/sweeps`、`run_hw_sio_scan`、`run_hw_sio_sweep`
- **JTAG**：`runtest_hw_jtag`、`scan_dr_hw_jtag`、`scan_ir_hw_jtag`、`run_state_hw_jtag`
- **SysMon/HBM**：`get_hw_sysmons`、`get_hw_hbms`、`get_hw_hbmmcs`、`get_hw_migs`、`refresh_hw_hbm/hbmmc/mig/sysmon`、`report_hw_mig`

### 调试核设置（实现前）
- `create_debug_core`、`delete_debug_core`、`get_debug_cores`、`create_debug_port`、`delete_debug_port`、`get_debug_ports`、`connect_debug_port`、`disconnect_debug_port`、`modify_debug_ports`、`implement_debug_core`、`report_debug_core`、`write_debug_probes`

### DRC 与方法学
- `report_drc`、`report_methodology`、`create_drc_check`、`create_drc_ruledeck`、`add_drc_checks`、`get_drc_checks`、`get_drc_violations`、`create_waiver`、`get_waivers`、`write_waivers`、`report_waivers`

### 报告（通用）
- `report_utilization`、`report_power`、`report_timing`、`report_timing_summary`、`report_drc`、`report_methodology`、`report_clock_utilization`、`report_clock_networks`、`report_clock_interaction`、`report_design_analysis`、`report_qor_assessment`、`report_qor_suggestions`、`report_ram_utilization`、`report_route_status`、`report_ssn`、`report_io`、`report_carry_chains`、`report_phys_opt`、`report_incremental_reuse`、`report_config_implementation`、`report_control_sets`、`report_environment`、`report_param`、`report_property`、`report_slr_crossing`、`report_synchronizer_mtbf`、`report_transformed_primitives`、`version`

### 布局规划
- `create_pblock`、`delete_pblocks`、`get_pblocks`、`resize_pblock`、`add_cells_to_pblock`、`remove_cells_from_pblock`、`move_pblock`、`place_cell`、`unplace_cell`、`swap_locs`、`create_power_rail`、`delete_power_rails`、`get_power_rails`、`add_to_power_rail`、`remove_from_power_rail`、`delete_rpm`

### 器件查询
- `get_bels`、`get_bel_pins`、`get_sites`、`get_site_pins`、`get_site_pips`、`get_tiles`、`get_nodes`、`get_pips`、`get_wires`、`get_clock_regions`、`get_iobanks`、`get_io_standards`、`get_slrs`、`get_speed_models`、`get_pkgpin_nibbles`、`get_pkgpin_bytegroups`、`find_routing_path`

### 板级
- `current_board`、`current_board_part`、`get_boards`、`get_board_parts`、`get_board_components`、`get_board_component_interfaces`、`get_board_component_modes`、`get_board_component_pins`、`get_board_bus_nets`、`get_board_buses`、`get_board_interface_ports`、`get_board_parameters`、`get_board_part_interfaces`、`get_board_part_pins`、`get_board_ip_preferences`、`get_board_jumpers`、`apply_board_connection`、`validate_board_files`、`list_board_parameters`

### 对象模型与属性
- `get_cells`、`get_nets`、`get_pins`、`get_ports`、`get_clocks`、`get_property`、`set_property`、`list_property`、`list_property_value`、`report_property`、`reset_property`、`filter`、`get_selected_objects`、`get_highlighted_objects`、`mark_objects`
- 对象类型：Cell、Pin、Port、Net、Clock、Bel、BelPin、Site、SitePin、Tile、Node、Pip、Wire、ClockRegion、IOBank、IOStandard、PackagePin、TimingPath、TimingArc

### 网表编辑
- `create_cell`、`remove_cell`、`rename_cell`、`create_net`、`remove_net`、`rename_net`、`create_pin`、`remove_pin`、`rename_pin`、`connect_net`、`disconnect_net`、`rename_port`、`rename_ref`、`resize_net_bus`、`resize_pin_bus`、`tie_unused_pins`、`add_qor_checks`、`create_dataflow_design`、`get_dataflow_paths`

### NOC（片上网络，用于 Versal）
- `create_noc_connection`、`create_noc_interface`、`delete_noc_connection`、`delete_noc_interface`、`get_noc_connections`、`get_noc_interfaces`、`get_noc_logical_instances`、`get_noc_logical_paths`、`get_noc_net_routes`、`clear_noc_solution`、`read_noc_solution`、`write_noc_solution`、`report_noc_qos`、`run_noc_compiler`、`set_noc_phase`、`write_noc_qos`、`update_noc_qos`、`validate_noc`

### 动态功能交换（DFX/部分重配置）
- `create_partition_def`、`create_reconfig_module`、`create_pr_configuration`、`delete_partition_defs`、`delete_reconfig_modules`、`delete_pr_configurations`、`get_partition_defs`、`get_reconfig_modules`、`get_pr_configurations`、`setup_pr_configurations`、`current_pr_configuration`

### 波形查看器
- `add_wave`、`add_wave_divider`、`add_wave_group`、`add_wave_marker`、`add_wave_virtual_bus`、`create_wave_config`、`open_wave_config`、`close_wave_config`、`save_wave_config`、`current_wave_config`、`get_wave_configs`、`get_waves`、`move_wave`、`remove_wave`、`select_wave_objects`

### 引脚规划
- `create_port`、`remove_port`、`create_interface`、`delete_interface`、`place_ports`、`set_package_pin_val`、`make_diff_pair_ports`、`split_diff_pair_ports`、`resize_port_bus`

### 功耗
- `report_power`、`report_power_opt`、`power_opt_design`、`set_operating_conditions`、`reset_operating_conditions`、`set_switching_activity`、`reset_switching_activity`、`read_saif`、`set_power_opt`、`delete_power_results`

### GUI 控制
- `start_gui`、`stop_gui`、`show_schematic`、`show_objects`、`select_objects`、`unselect_objects`、`highlight_objects`、`unhighlight_objects`、`mark_objects`、`unmark_objects`、`redo`、`undo`、`startgroup`、`endgroup`、`create_gui_custom_command`

### 平台（Vitis）
- `open_hw_platform`、`write_hw_platform`、`write_hw_platform_metadata`、`validate_hw_platform`

---

## 4. Vivado TCL 语法要点

### 命令命名约定
- `get_*` — 查询对象
- `set_*` — 设置值/属性
- `report_*` — 生成报告
- `create_*` / `delete_*` — 创建/销毁对象
- `read_*` / `write_*` — 文件 IO
- 扁平命名空间（无子命令），下划线分隔的动词-名词

### 带过滤的对象查询
```tcl
# 基本查询
get_cells *
get_cells */inst_1
get_cells -hierarchical inst_*

# 按属性过滤
get_cells * -hierarchical -filter "lib_cell == FD"
get_cells * -hierarchical -filter "lib_cell =~ FD*"
get_cells * -hierarchical -filter {lib_cell =~ FD* && loc != ""}

# 通过 -of 获取对象关系
get_pins -of [get_cells inst_1]
get_nets -of [get_pins inst_1/D]
get_cells -of [get_nets my_net]

# 属性查询
get_property lib_cell [get_cells inst_1]
report_property [get_cells inst_1]
set_property loc OLOGIC_X1Y27 [get_cells inst_1]
```

### 特殊字符处理
```tcl
# 总线索引 — 使用大括号或圆括号
add_wave {bus[4]}     ;# 大括号用于方括号
add_wave bus(4)       ;# 圆括号无需大括号

# Verilog 转义标识符 — 使用大括号
add_wave {\my wire }  ;# 闭合大括号前需要空格

# VHDL 扩展标识符 — 每个特殊字符加反斜杠
add_wave \\my\\ sig\\
```

### 错误处理
```tcl
if {[catch {<command>} result]} {
    puts "Error: $result"
    puts $ERRORINFO
}
# 命令返回 TCL_OK 或 TCL_ERROR
```

### Tcl.pre 和 Tcl.post 钩子
每个设计流程步骤都支持用于自定义的 pre/post 钩子脚本。
```tcl
# 钩子脚本路径是相对的：
get_property DIRECTORY [current_project]
get_property DIRECTORY [current_run]
```

---

## 5. 完整工作流程模板

### 模板 A：工程模式 — RTL 到比特流
```tcl
# 创建项目
create_project my_project ./my_project -part xc7k70tfbg484-2

# 添加源文件
add_files {./src/top.v ./src/module1.v ./src/module2.v}
add_files -fileset constrs_1 ./constraints/timing.xdc
update_compile_order -fileset sources_1

# 启动综合
launch_runs synth_1
wait_on_run synth_1

# 打开综合结果，生成报告
open_run synth_1 -name netlist_1
report_timing_summary -delay_type max -file syn_timing.rpt
report_power -file syn_power.rpt

# 启动实现到比特流
launch_runs impl_1 -to_step write_bitstream
wait_on_run impl_1

# 打开实现结果，生成报告
open_run impl_1
report_timing_summary -delay_type min_max -file imp_timing.rpt
report_power -file imp_power.rpt
report_utilization -file imp_util.rpt

# 可选：打开 GUI
start_gui
```

### 模板 B：非工程模式 — RTL 到比特流
```tcl
# 步骤 0：设置
set outputDir ./output
file mkdir $outputDir

# 步骤 1：读取源文件
read_verilog {./src/top.v ./src/module1.v}
read_xdc ./constraints/timing.xdc

# 步骤 2：综合
synth_design -top top -part xc7k70tfbg484-2
write_checkpoint -force $outputDir/post_synth.dcp
report_timing_summary -file $outputDir/post_synth_timing.rpt
report_power -file $outputDir/post_synth_power.rpt

# 步骤 3：实现
opt_design
place_design
# 可选：phys_opt_design
write_checkpoint -force $outputDir/post_place.dcp
report_timing_summary -file $outputDir/post_place_timing.rpt

# 步骤 4：布线
route_design
write_checkpoint -force $outputDir/post_route.dcp
report_timing_summary -file $outputDir/post_route_timing.rpt
report_timing -sort_by group -max_paths 100 -path_type summary -file $outputDir/post_route_timing_detail.rpt
report_clock_utilization -file $outputDir/clock_util.rpt
report_utilization -file $outputDir/post_route_util.rpt
report_power -file $outputDir/post_route_power.rpt
report_drc -file $outputDir/imp_drc.rpt

# 步骤 5：生成输出
write_bitstream -force $outputDir/top.bit
write_verilog -force $outputDir/impl_netlist.v
write_xdc -no_fixed_only -force $outputDir/impl.xdc
```

### 模板 C：IP Integrator 块设计
```tcl
# 使用板级创建项目
create_project my_bd_project ./my_bd_project -part xc7z020clg484-1
set_property board_part xilinx.com:zc702:part0:1.4 [current_project]

# 创建块设计
create_bd_design "system"

# 添加 IP
create_bd_cell -type ip -vlnv xilinx.com:ip:processing_system7:5.5 ps7_0
create_bd_cell -type ip -vlnv xilinx.com:ip:axi_gpio:2.0 axi_gpio_0

# 运行自动化
apply_bd_automation -rule xilinx.com:bd_rule:processing_system7 \
    -config {make_external "FIXED_IO, DDR"} [get_bd_cells ps7_0]
apply_bd_automation -rule xilinx.com:bd_rule:axi4 \
    -config {Master "/ps7_0/M_AXI_GP0"} [get_bd_intf_pins axi_gpio_0/S_AXI]

# 分配地址
assign_bd_address

# 验证并保存
validate_bd_design
save_bd_design

# 生成包装器并构建
make_wrapper -files [get_files system.bd] -top
add_files -norecurse ./my_bd_project/my_bd_project.gen/sources_1/bd/system/hdl/system_wrapper.v

# 综合并实现
launch_runs synth_1
wait_on_run synth_1
launch_runs impl_1 -to_step write_bitstream
wait_on_run impl_1

# 导出硬件到 Vitis
write_hw_platform -fixed -include_bit -force ./system_wrapper.xsa
```

### 模板 D：硬件编程
```tcl
# 打开硬件管理器
open_hw_manager

# 连接到硬件服务器
connect_hw_server -url localhost:3121
open_hw_target

# 获取设备
current_hw_device [get_hw_devices xc7k70t_0]
refresh_hw_device [current_hw_device]

# 编程设备
set_property PROGRAM.FILE {./output/top.bit} [current_hw_device]
set_property PROBES.FILE {./output/top.ltx} [current_hw_device]
program_hw_devices [current_hw_device]

# 读取 ILA 数据
refresh_hw_device [current_hw_device]
set ila [get_hw_ilas -of_objects [current_hw_device]]
set_property TRIGGER_COMPARE_VALUE eq1'b1 \
    [get_hw_probes trigger_signal -of_objects $ila]
run_hw_ila $ila
wait_on_hw_ila $ila
display_hw_ila_data [upload_hw_ila_data $ila]

# 断开连接
close_hw_target
disconnect_hw_server
close_hw_manager
```

### 模板 E：调试核插入
```tcl
# 综合后，实现前
open_run synth_1

# 创建 ILA 核
create_debug_core u_ila_0 ila
set_property C_DATA_DEPTH 1024 [get_debug_cores u_ila_0]
set_property C_TRIGIN_EN false [get_debug_cores u_ila_0]
set_property C_INPUT_PIPE_STAGES 0 [get_debug_cores u_ila_0]

# 连接时钟
set_property port_width 1 [get_debug_ports u_ila_0/clk]
connect_debug_port u_ila_0/clk [get_nets clk]

# 添加探针信号
set_property port_width 8 [get_debug_ports u_ila_0/probe0]
connect_debug_port u_ila_0/probe0 [get_nets {data[0] data[1] data[2] data[3] data[4] data[5] data[6] data[7]}]

# 创建额外的探针
create_debug_port u_ila_0 probe
set_property port_width 1 [get_debug_ports u_ila_0/probe1]
connect_debug_port u_ila_0/probe1 [get_nets valid]

# 实现调试核
implement_debug_core

# 写入调试探针文件
write_debug_probes -force ./output/top.ltx

# 继续实现
launch_runs impl_1 -to_step write_bitstream
wait_on_run impl_1
```

---

## 6. 文档参考图

| 文档 | 内容 | 何时查阅 |
|------|------|----------|
| UG835 | TCL 命令参考（所有命令、语法、示例） | 命令详情、参数、示例 |
| UG892 | 设计流程概述 | 流程架构、工程 vs 非工程模式 |
| UG893 | Vivado IDE | GUI 功能、流程导航器 |
| UG894 | 使用 Tcl 脚本 | Tcl 编程模式、高级脚本 |
| UG895 | 系统级设计入口 | RTL 入口、源文件管理 |
| UG896 | 使用 IP 设计 | IP 配置、XCI 文件、IP 目录 |
| UG899 | I/O 和时钟规划 | 引脚分配、I/O 标准 |
| UG900 | 逻辑仿真 | Vivado 仿真器、波形分析 |
| UG901 | 综合 | 综合策略、属性、编码指南 |
| UG903 | 使用约束 | XDC/SDC 约束语法、时序约束 |
| UG904 | 实现 | Opt/Place/Route 策略、ECO 流程 |
| UG906 | 设计分析与收敛 | 时序收敛、分析技术 |
| UG908 | 编程与调试 | 硬件管理器、ILA、VIO、JTAG |
| UG994 | IP 子系统（IP Integrator） | 块设计、AXI 互连 |
| UG1399 | Vitis HLS（中文） | C 到 RTL 综合 |