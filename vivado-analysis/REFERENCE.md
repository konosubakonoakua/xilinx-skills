# Vivado 设计分析完整参考

来自 UG906（v2025.2）的完整命令语法和参考表。

## 1. report_timing 完整语法

```tcl
report_timing [-from <args>] [-rise_from <args>] [-fall_from <args>]
              [-to <args>] [-rise_to <args>] [-fall_to <args>]
              [-through <args>] [-rise_through <args>] [-fall_through <args>]
              [-delay_type <arg>] [-setup] [-hold]
              [-max_paths <arg>] [-nworst <arg>] [-unique_pins]
              [-sort_by <arg>] [-input_pins] [-no_header]
              [-path_type <arg>] [-slack_lesser_than <arg>]
              [-slack_greater_than <arg>]
              [-group <args>] [-no_report_unconstrained]
              [-of_objects <args>] [-cell <args>]
              [-significant_digits <arg>]
              [-column_style <arg>]
              [-file <arg>] [-append] [-name <arg>]
              [-rpx <arg>] [-return_string]
              [-routed_nets] [-no_detour]
              [-quiet] [-verbose]
```

### 常见模式
```tcl
# 快速：10 条最差 setup 路径
report_timing -max_paths 10 -sort_by slack

# 特定路径
report_timing -from [get_cells src_reg] -to [get_cells dst_reg]

# Hold 分析
report_timing -delay_type min -max_paths 10

# 通过特定网络
report_timing -through [get_nets critical_net]

# 仅负 slack 路径
report_timing -slack_lesser_than 0 -max_paths 100

# 同时 setup 和 hold
report_timing -delay_type min_max -max_paths 10

# 组特定
report_timing -group clk_100 -max_paths 20

# 带输入引脚的详细路径
report_timing -input_pins -max_paths 1
```

## 2. report_timing_summary 语法

```tcl
report_timing_summary [-delay_type <arg>] [-no_detailed_paths]
                      [-setup] [-hold] [-max_paths <arg>]
                      [-nworst <arg>] [-significant_digits <arg>]
                      [-path_type <arg>] [-no_header]
                      [-check_timing_verbose]
                      [-report_unconstrained]
                      [-datasheet]
                      [-cells <args>] [-input_pins]
                      [-routable_nets] [-unique_pins]
                      [-slack_lesser_than <arg>]
                      [-file <arg>] [-append] [-name <arg>]
                      [-rpx <arg>] [-return_string]
                      [-quiet] [-verbose]
```

**重要：** 不包括总线 skew 约束。单独运行 `report_bus_skew`。

### 时序汇总报告部分
| 部分 | 内容 |
|------|------|
| 常规信息 | 设计名称、器件、速度等级、Vivado 版本、使用的 Tcl 选项 |
| 计时器设置 | 多角配置、悲观主义消除、飞行延迟、preset/clear 弧 |
| 设计时序汇总 | WNS/TNS（setup），WHS/THS（hold），WPWS/TPWS（脉冲宽度）|
| 时钟汇总 | 所有时钟：名称、周期、波形、频率 |
| 方法学汇总 | 最近一次 report_methodology 运行中的违规 |
| 检查时序 | 缺失/不完整约束（no_clock、no_input_delay 等）|
| 站内时钟路径 | 每时钟域的最差 slack（相同时钟源和目标时钟）|
| 站间时钟路径 | 不同时钟域之间的最差 slack |
| 其他路径组 | 用户定义的路径组 |
| 用户忽略的路径 | 被 false_path 或类似约束排除的路径 |
| 未约束路径 | 无时序要求的路径 |

### 设计时序汇总指标
| 指标 | 描述 |
|------|------|
| WNS（最差负 Slack）| 所有最大延迟（setup）路径中最差的 slack |
| TNS（总负 Slack）| 每个端点的所有 WNS 违规之和 |
| WHS（最差保持 Slack）| 所有最小延迟（hold）路径中最差的 slack |
| THS（总保持 Slack）| 每个端点的所有 WHS 违规之和 |
| WPWS（最差脉冲宽度 Slack）| 脉冲宽度检查的最差 slack |
| TPWS（总脉冲宽度 Slack）| 每个引脚的所有 WPWS 违规之和 |

### 检查时序类别
| 检查 | 描述 |
|------|------|
| `pulse_width_clock` | 仅有脉冲宽度检查、无 setup/hold 的时钟引脚 |
| `no_input_delay` | 缺少输入延迟约束的非时钟输入端口 |
| `no_clock` | 未被定义时序时钟到达的时钟引脚 |
| `constant_clock` | 连接到 GND/VCC/静态数据的时钟信号 |
| `unconstrained_internal_endpoints` | 无时序要求的路径端点 |
| `no_output_delay` | 无输出延迟约束的非时钟输出端口 |
| `multiple_clock` | 被多个时序时钟到达的时钟引脚 |
| `generated_clocks` | 主源不在同一时钟树中的生成时钟 |
| `loops` | 组合循环（Vivado 自动断开）|
| `partial_input_delay` | 仅 min 或 max 输入延迟的输入端口 |
| `partial_output_delay` | 仅 min 或 max 输出延迟的输出端口 |
| `latch_loops` | 通过锁存器影响时间借用的循环 |

## 3. report_qor_assessment 语法

```tcl
report_qor_assessment [-max_paths <arg>]
                      [-full_assessment_details]
                      [-csv_output_dir <arg>]
                      [-exclude_methodology_checks]
                      [-file <arg>] [-append] [-name <arg>]
                      [-rpx <arg>] [-return_string]
                      [-quiet] [-verbose]
```

### 自动终止属性
```tcl
# 停止低于阈值的运行
set_property MIN_RQA_SCORE 3 [current_run]

# 非工程模式，手动检查：
set rqa_score [get_qor_assessment]
```

## 4. report_qor_suggestions 语法

```tcl
report_qor_suggestions [-max_paths <arg>]
                       [-max_strategies <arg>]
                       [-report_all_suggestions]
                       [-of_objects <args>]
                       [-cells <args>]
                       [-csv_output_dir <arg>]
                       [-file <arg>] [-append] [-name <arg>]
                       [-rpx <arg>] [-return_string]
                       [-quiet] [-verbose]
```

### 建议工作流程命令
```tcl
# 生成并查看建议
report_qor_suggestions -name qor_suggestions_1

# 导出建议到文件
write_qor_suggestions suggestions.rqs
write_qor_suggestions -strategy_dir ./ml_strategies suggestions.rqs
write_qor_suggestions -disable_dont_touch suggestions.rqs

# 在下次运行中导入建议
read_qor_suggestions suggestions.rqs
```

### 建议类别
| 类别 | 评估内容 |
|------|----------|
| Clocking | 时钟 skew 问题 |
| Congestion | 布线拥塞结构 |
| Utilization | 资源使用水平 |
| Timing | 关键时序路径 |
| Netlist | DONT_TOUCH、高扇出网络 |
| XDC | 约束问题 |
| Strategy | 基于 ML 的实现运行策略 |

### 建议属性
| 属性 | 描述 |
|------|------|
| GENERATED_AT | 建议创建的设计阶段（例如 opt_design）|
| APPLICABLE_FOR | 必须应用建议的阶段 |
| SOURCE | RQS 文件或 current_run |
| AUTOMATIC | Yes/No — Vivado 是否自动应用 |
| SUGGESTION_SCOPE | GLOBALSCOPE 或 OOC 顶层模块 |

## 5. report_design_analysis 完整语法

```tcl
report_design_analysis [-name <arg>]
                       [-file <arg>] [-append]
                       [-return_string]
                       # 时序选项：
                       [-timing] [-max_paths <arg>]
                       [-setup] [-hold] [-delay_type <arg>]
                       [-logic_level_distribution]
                       [-logic_level_dist_paths <arg>]
                       [-logic_levels <arg>]
                       [-max_level <arg>] [-min_level <arg>]
                       [-end_point_clock <arg>]
                       [-routed_vs_estimated]
                       [-extend_analysis]
                       [-of_timing_paths <args>]
                       [-return_timing_paths]
                       [-csv <arg>]
                       # 复杂度选项：
                       [-complexity]
                       [-hierarchical_depth <arg>]
                       [-rent_greater_than <arg>]
                       [-instances_greater_than <arg>]
                       [-instances_lesser_than <arg>]
                       [-av_fanout_greater_than <arg>]
                       [-bounding_boxes]
                       # 拥塞选项：
                       [-congestion]
                       [-min_congestion_level <arg>]
                       # QoR 摘要：
                       [-qor_summary]
                       [-json <arg>]
                       # 常规：
                       [-cells <args>]
                       [-disable_flight_delays]
                       [-quiet] [-verbose]
```

### 常见模式
```tcl
# 完整时序分析（每组 10 条最差路径）
report_design_analysis -timing -max_paths 10

# 逻辑层级分布
report_design_analysis -timing -logic_level_distribution

# 复杂度分析
report_design_analysis -complexity -hierarchical_depth 3

# 拥塞分析（级别 5+）
report_design_analysis -congestion -min_congestion_level 5

# 组合时序 + 拥塞
report_design_analysis -timing -congestion -max_paths 20

# QoR 摘要为 JSON
report_design_analysis -qor_summary -json qor_summary.json

# CSV 导出到外部工具
report_design_analysis -timing -csv timing_analysis.csv

# 扩展分析：显示到起点和从终点的最差路径
report_design_analysis -timing -extend_analysis -max_paths 10
```

### 复杂度字段默认值
| 选项 | 默认值 |
|------|--------|
| `-hierarchical_depth` | 2 |
| `-rent_greater_than` | 0.6 |
| `-instances_greater_than` | 15,000 |
| `-instances_lesser_than` | 100,000 |
| `-av_fanout_greater_than` | 3.0 |

## 6. report_methodology 语法

```tcl
report_methodology [-name <arg>]
                    [-cells <args>]
                    [-checks <args>]
                    [-file <arg>] [-append]
                    [-return_string]
                    [-rpx <arg>]
                    [-quiet] [-verbose]
```

三个检查阶段：RTL lint → 基于网表 → 实现

## 7. report_utilization 语法

```tcl
report_utilization [-name <arg>]
                    [-cells <args>]
                    [-exclude_cells <args>]
                    [-pblocks <args>]
                    [-exclude_child_pblocks]
                    [-exclude_non_assigned]
                    [-slr]
                    [-packthru]
                    [-hierarchical]
                    [-hierarchical_depth <arg>]
                    [-hierarchical_percentage]
                    [-hierarchical_min_primitive_count <arg>]
                    [-spreadsheet_table <args>]
                    [-spreadsheet_depth <arg>]
                    [-file <arg>] [-append]
                    [-return_string]
                    [-quiet] [-verbose]
```

### 输出部分（UltraScale/UltraScale+）
| 部分 | 内容 |
|------|------|
| Netlist Logic | LUT、MuxFx、寄存器、LUT 作为内存、LUT-FF 对、Carry |
| CLB Distribution | Slice 细节、LUT 组合（O5/O6）、控制集 |
| BLOCKRAM | BlockRAM、UltraRAM、FIFO |
| ARITHMETIC | DSP 资源 |
| I/O Resources | IOB、ISERDES、OSERDES |
| Clocking Resources | BUFG、MMCM、PLL |
| Device-Specific | STARTUPE2、XADC 等 |
| Primitive Type Count | 按使用量排序 |
| SLR Crossing Utilization | 跨 SLR 资源 |

### SLR 利用率表（带 -slr 选项）
| 表 | 内容 |
|-----|------|
| SLR Connectivity | 跨 SLR 连接（每方向 TX/RX）|
| SLR Connectivity Matrix | SLR 对之间的方向性交叉计数 |
| SLR CLB Logic and Dedicated Block Utilization | 每 SLR 资源使用 |
| SLR IO Utilization | 每 SLR I/O 使用 |

### Pblock 利用率列（带 -pblocks 选项）
| 列 | 描述 |
|-----|------|
| Parent | 仅分配给父 Pblock 的资源 |
| Child | 仅分配给子 Pblock 的资源 |
| Non-Assigned | 在 Pblock 区域中但未分配给父或子的资源 |
| Used | Pblock 区域中使用的总资源 |
| Fixed | 由 LOC 约束固定的资源 |
| Available | Pblock 区域中的总资源 |
| Util% | Used / Available |

## 8. report_cdc 语法

```tcl
report_cdc [-name <arg>]
           [-from <args>] [-to <args>]
           [-cells <args>]
           [-severity <args>]
           [-details]
           [-summary]
           [-file <arg>] [-append]
           [-return_string]
           [-quiet] [-verbose]
```

## 9. report_bus_skew 语法

```tcl
report_bus_skew [-name <arg>]
                [-max_paths <arg>]
                [-significant_digits <arg>]
                [-file <arg>] [-append]
                [-return_string]
                [-rpx <arg>]
                [-quiet] [-verbose]
```

## 10. report_drc 语法

```tcl
report_drc [-name <arg>]
           [-checks <args>] [-ruledecks <args>]
           [-file <arg>] [-append]
           [-return_string]
           [-rpx <arg>]
           [-quiet] [-verbose]
```

## 11. create_waiver 完整语法

```tcl
# 从违规对象
create_waiver -of_objects <violations> -description <string> [-user <name>]

# 从命令行
create_waiver -id <check_ID> -type <CDC|DRC|Methodology>
              -objects <objects> -string <strings>
              -description <string> [-user <name>]
```

### 豁免通配符
| 关键字 | 匹配 |
|--------|------|
| `*CELL` | 任何单元 |
| `*NET` | 任何网络 |
| `*PIN` | 任何引脚 |
| `*PORT` | 任何端口 |
| `*SITE` | 任何站点 |
| `*TITLE` | 任何标题 |
| `*BEL` | 任何 BEL |
| `*PKGBANK` | 任何封装 bank |
| `*CLKREGION` | 任何时钟区域 |
| `*CLOCK` | 任何时钟 |
| `*PBLOCK` | 任何 Pblock |
| `*` | 任何字符串 |

### 豁免管理
```tcl
get_waivers [-type <CDC|DRC|Methodology>] [-filter <expr>]
delete_waivers [<waivers>]
write_waivers <filename>
# 导入：read_xdc <filename> 或 source <filename>
```

## 12. 数据流分析命令

```tcl
# 创建简化的网表用于数据流分析
create_dataflow_design -min_bus_width <value>   ;# 默认：16

# 提取数据流路径
get_dataflow_paths [-from <cells>] [-to <cells>] [-through <cells>]
                   [-max_depth <integer>]    ;# 默认：10
                   [-max_paths <integer>]    ;# 默认：100
                   [-min_width <integer>]    ;# 默认：1
```

## 13. 消息配置

```tcl
# 更改消息严重性
set_msg_config -id <msg_id> -new_severity <severity>

# 示例：提升为关键警告
set_msg_config -id "Common 17-81" -new_severity "CRITICAL WARNING"

# 抑制消息
set_msg_config -id <msg_id> -suppress
```

## 14. 时钟相移器件默认值

| 器件系列 | 默认 PHASESHIFT_MODE | 相移建模 |
|----------|------------------------|----------|
| 7 Series | WAVEFORM | 时钟波形边沿修改 |
| UltraScale | WAVEFORM | 时钟波形边沿修改 |
| UltraScale+ | LATENCY | MMCM/PLL 插入延迟 |
| Versal | LATENCY | MMCM/PLL 插入延迟 |

```tcl
# 覆盖相移模式
set_property PHASESHIFT_MODE {WAVEFORM|LATENCY} [get_cells mmcm_inst]
```

## 15. QoR 评估分数参考

| 分数 | 含义 | 典型操作 |
|------|------|----------|
| 1 | 设计可能无法完成实现 | 主要 RTL 重新设计，减少利用率 |
| 2 | 设计将完成但无法满足时序 | 显著优化，策略更改 |
| 3 | 设计可能无法满足时序 | 针对性修复，尝试替代策略 |
| 4 | 设计可能满足时序 | 轻微约束/策略调整 |
| 5 | 设计将满足时序 | 继续生成比特流 |

### 评估类别
| 类别 | 检查 | 阈值行为 |
|------|------|----------|
| Utilization | 器件/SLR/Pblock 资源水平 | 超出则 REVIEW |
| Netlist | DONT_TOUCH，高扇出 > 10K | 存在则 REVIEW |
| Clocking | Setup/hold 时钟 skew | 过度则 REVIEW |
| Congestion | 布线拥塞结构 | 级别 >= 5 则 REVIEW |
| Timing | WNS/TNS/WHS/THS，网络/LUT 预算 | 负值则 REVIEW |

### ML 策略可用性要求
- opt_design 指令：Default 或 Explore
- 所有实现指令：一致 Default 或 Explore（不混合）
- phys_opt_design：必须启用
- 设计必须完全布线
- 目标器件：仅 UltraScale 或 UltraScale+

## 16. CDC 规则优先级（部分）

| 规则 | 描述 | 严重性 | 安全性 |
|------|------|--------|--------|
| CDC-18 | 使用 HARD_SYNC 同步 | Info | Safe |
| CDC-13 | 非 FD 原语上的 1 位 CDC | Critical | Unsafe |
| CDC-14 | 非 FD 原语上的多位 CDC | Critical | Unsafe |
| CDC-17 | MUX 保持类型 | Warning | Safe |
| CDC-16 | MUX 类型 | Warning | Safe |

## 17. 预定义报告策略

| 策略名称 | 阶段 | 包含的报告 |
|----------|------|------------|
| Vivado 综合默认报告 | 综合 | 仅利用率 |
| Vivado 实现默认报告 | 实现 | 标准集 |
| UltraFast 设计方法学报告 | 实现 | 方法学符合性 |
| Performance Explore 报告 | 实现 | 时序探索 |
| 时序收敛报告 | 实现 | 详细时序分析 |
| 无报告 | 两者 | 无 |

## 18. 计时器设置参考

| 设置 | 描述 | 默认 |
|------|------|------|
| Enable Multi-Corner Analysis | 所有配置角 的时序分析 | Yes |
| Enable Pessimism Removal | 消除公共节点处的时钟 skew | Yes（始终保持启用）|
| Enable Input Delay Default Clock | 对未约束输入端口应用空输入延迟 | No |
| Enable Preset / Clear Arcs | 通过异步控制引脚的时序 | No |
| Disable Flight Delays | 从 I/O 时序中排除封装延迟 | No |

### 多角延迟类型
| 值 | 描述 |
|-----|------|
| `none` | 禁用该角的时序 |
| `max` | Setup 和 recovery 检查（最大延迟）|
| `min` | Hold 和 removal 检查（最小延迟）|
| `min_max` | 最小和最大延迟（推荐）|

### 互连延迟模型（set_delay_model）
| 模式 | 描述 | 用于 |
|------|------|------|
| Estimated | 基于理想布局、驱动器特性、扇出 | 综合后 |
| Actual | 来自布线网络的真实硬件延迟 | 实现后 |
| None | 所有网络延迟设置为零 | 仅逻辑分析 |

## 19. report_slr_crossing 语法

```tcl
report_slr_crossing [-cells <args>]
                    [-fanout_greater_than <arg>]
                    [-max_nets <arg>]
                    [-file <arg>] [-append]
                    [-return_string]
                    [-quiet] [-verbose]
```

### 常见模式
```tcl
# 扇出 > 100 的网络，限制为 20 条
report_slr_crossing -fanout_greater_than 100 -max_nets 20

# 限定到特定单元
report_slr_crossing -cells [get_cells [list cellA cellB]]
```