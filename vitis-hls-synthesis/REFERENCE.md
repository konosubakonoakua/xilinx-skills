# Vitis HLS 综合完整参考手册

## HLS 编程模型

### 任务语义
**阻塞 vs 非阻塞**：
- 阻塞：`read()`、`write()` 等待数据可用
- 非阻塞：`read_nb()`、`write_nb()` 立即返回状态标志

**控制驱动 vs 数据驱动**：
- 控制驱动：由控制信号触发，适用于状态机
- 数据驱动：由数据可用性触发，适用于流式流水线

### 设计范式
**可编程逻辑**：单控制流，算法密集型应用
**生产者-消费者**：主线程 + 工作线程，并行处理
**流式数据**：FIFO 连接的任务链，数据流处理

## 终端命令
### Vitis 环境设置
```bash
# 设置 Vitis 环境
source <Vitis_Installation_Directory>/settings64.sh

# 启动 Vitis IDE
vitis -w <workspace>

# 启动 Vitis HLS 独立模式
vitis-hls
```

### 综合命令
```bash
# 使用配置文件综合
v++ -c --mode hls --config <config_file.cfg>

# 运行单独流程步骤
vitis-run --mode hls --csim --config <config_file>
vitis-run --mode hls --csynth --config <config_file>
vitis-run --mode hls --cosim --config <config_file>
vitis-run --mode hls --impl --config <config_file>
vitis-run --mode hls --package --config <config_file>
```

### 项目管理
```bash
# 创建新项目
mkdir -p <project_name>/src
mkdir -p <project_name>/tb

# 清理构建产物
rm -rf <project_name>/.Xil/
rm -rf <project_name>/build/
```

## Tcl 脚本命令
```tcl
# 创建/打开项目
open_project <project_name> -part <part_number>

# 设置顶层函数
set_top <top_function_name>

# 添加源文件
add_files src/kernel.cpp
add_files -tb tb/testbench.cpp

# C 仿真
csim_design -clean -O

# 综合
csynth_design

# 联合仿真
cosim_design -tool xsim -trace_level all

# 导出 IP
export_design -format ip_catalog -vendor xilinx.com -library hls -version 1.0

# 关闭项目
close_project
```

## 配置文件格式（.cfg）
### 常规配置
```ini
# 常规设置
part=xcvu11p-flga2577-1-e
clock=8
clock_uncertainty=15%
flow_target=vitis

# 数组分区配置
config_array_partition=throughput-driven

# 循环展开 tripcount 阈值
config_tripcount_threshold=16

# RTL 配置
config_rtl.reset_level=low
config_rtl.reset_async=1
config_rtl.fsm_encoding=onehot

# Dataflow 配置
config_dataflow -depth=64
config_dataflow -strict=1
```

### HLS 配置
```ini
[hls]
# 源文件
syn.file=src/kernel.cpp
syn.top=kernel

# 测试平台
tb.file=tb/testbench.cpp

# C 仿真设置
csim.O=true
csim.clean=true
csim.sanitize_address=true
csim.sanitize_undefined=true

# 联合仿真设置
cosim.O=true
cosim.trace_level=port
cosim.wave_debug=true
cosim.enable_dataflow_profiling=true
cosim.enable_tasks_profiling=true

# 顶层函数规范
syn.top=kernel_top
```

### 接口配置
```ini
[hls]
# 时钟使能
syn.interface.clock_enable=1

# 64 位寻址
syn.interface.m_axi_addr64=1

# 对齐字节大小
syn.interface.m_axi_alignment_byte_size=64

# 接口延迟
syn.interface.m_axi_latency=21

# 最大位宽
syn.interface.m_axi_max_bitwidth=512

# 自动端口位宽扩展
syn.interface.m_axi_max_widen_bitwidth=512

# Outstanding 读请求数
syn.interface.m_axi_num_read_outstanding=16

# Outstanding 写请求数
syn.interface.m_axi_num_write_outstanding=16

# 最大读突发长度
syn.interface.m_axi_max_read_burst_length=16

# 最大写突发长度
syn.interface.m_axi_max_write_burst_length=16

# 偏移机制
syn.interface.m_axi_offset=slave

# 邮箱功能
syn.interface.s_axilite_mailbox=both

# 自动创建最大端口
syn.interface.m_axi_auto_max_ports=false

# 自动 ID 通道
syn.interface.m_axi_auto_id_channel=true

# 缓冲实现
syn.interface.m_axi_buffer_impl=block_ram
```

### 指令配置（源 Pragmas 的替代）
```ini
[hls]
# 数组分区
syn.directive.array_partition=dct_2d.in_block type=cyclic factor=8 dim=1

# 函数内联
syn.directive.inline=DES10<SIZE,RATE>::calcRUN recursive

# Pipeline
syn.directive.pipeline=kernel.compute_loop II=1 rewind

# 循环展开
syn.directive.unroll=kernel.process_loop factor=4

# Dataflow
syn.directive.dataflow=kernel.top

# 操作绑定
syn.directive.bind_op=* impl=dsp latency=3
```

### 调试设置
```ini
[hls]
# 启用调试
syn.debug.enable=1
syn.debug.directory=debug

# RTL 设置
syn.rtl.reset=state
syn.rtl.reset_async=0
syn.rtl.reset_level=high
syn.rtl.fsm_encoding=gray
syn.rtl.deadlock_detection=hw
```

### Vivado 实现
```ini
[hls]
vivado.flow=impl
vivado.impl_strategy=Performance_Explore
vivado.optimization_level=2
vivado.report_level=1
```

### 操作符绑定
```ini
[hls]
# 使用 DSP 实现乘法器
syn.op=mul impl=dsp

# 使用 Fabric 实现加法器并具有 6 周期延迟
syn.op=add impl=fabric latency=6
```

## Pragma 优化指令
### 条件优化
```cpp
#pragma HLS if (OPT == 1) PIPELINE II=1
#pragma HLS if (OPT == 2) UNROLL factor=16

#pragma HLS if (TripCount > 20) PIPELINE II=1
#pragma HLS if (TripCount <= 20) UNROLL
```

### PIPELINE
```cpp
#pragma HLS PIPELINE II=1
#pragma HLS PIPELINE II=2 rewind
#pragma HLS PIPELINE style=flp  // flp/frp/stp
```

### UNROLL
```cpp
#pragma HLS UNROLL  // 完全展开
#pragma HLS UNROLL factor=4
#pragma HLS UNROLL skip_exit_check
#pragma HLS UNROLL off
```

### LOOP_FLATTEN
```cpp
#pragma HLS LOOP_FLATTEN off
#pragma HLS LOOP_FLATTEN factor=2
```

### LOOP_MERGE
```cpp
#pragma HLS LOOP_MERGE
#pragma HLS LOOP_MERGE off
```

### LOOP_TRIPCOUNT
```cpp
#pragma HLS LOOP_TRIPCOUNT min=16 max=64
#pragma HLS LOOP_TRIPCOUNT min=8 max=128 avg=64
#pragma HLS LOOP_TRIPCOUNT max=1024
```

### ARRAY_PARTITION
```cpp
#pragma HLS ARRAY_PARTITION variable=arr type=block factor=4
#pragma HLS ARRAY_PARTITION variable=arr type=cyclic factor=2 dim=1
#pragma HLS ARRAY_PARTITION variable=arr type=complete dim=0
#pragma HLS ARRAY_PARTITION variable=arr off=true
```

### ARRAY_RESHAPE
```cpp
#pragma HLS ARRAY_RESHAPE variable=arr type=block factor=2 dim=1
#pragma HLS ARRAY_RESHAPE variable=arr type=cyclic factor=2 dim=1
#pragma HLS ARRAY_RESHAPE variable=arr type=complete dim=1
#pragma HLS ARRAY_RESHAPE variable=container_arr object=item
```

### ARRAY_STENCIL
```cpp
#pragma HLS array_stencil variable=src
```

### AGGREGATE
```cpp
#pragma HLS AGGREGATE variable=my_struct compact=none
#pragma HLS AGGREGATE variable=my_struct compact=byte
#pragma HLS AGGREGATE variable=my_struct compact=bit
#pragma HLS AGGREGATE variable=my_struct compact=auto
```

### DISAGGREGATE
```cpp
#pragma HLS DISAGGREGATE variable=in
#pragma HLS DISAGGREGATE variable=out
#pragma HLS DISAGGREGATE variable=array_of_structs
#pragma HLS DISAGGREGATE variable=nested_struct->field
```

### DATAFLOW
```cpp
#pragma HLS DATAFLOW
```

### STREAM
```cpp
// 推荐方式：使用 hls::stream 类（Vitis HLS 2021.2+）
#include "hls_stream.h"
hls::stream<int> fifo("fifo");
#pragma HLS STREAM variable=fifo depth=64

// 或在声明时指定深度
hls::stream<int, 64> fifo_with_depth;

// 传统 pragma 方式（兼容旧版本）
#pragma HLS STREAM variable=fifo type=fifo depth=64
#pragma HLS STREAM variable=buf type=pipo depth=8
#pragma HLS STREAM variable=shared_buf type=shared
#pragma HLS STREAM variable=async_buf type=unsync depth=16
#pragma HLS STREAM variable=arr off=true
```

### INLINE
```cpp
#pragma HLS INLINE
#pragma HLS INLINE recursive
#pragma HLS INLINE off
```

### FUNCTION_INSTANTIATE
```cpp
#pragma HLS FUNCTION_INSTANTIATE variable=func
```

### INTERFACE
```cpp
// AXI4-Stream
#pragma HLS INTERFACE mode=axis port=stream_var
#pragma HLS INTERFACE mode=axis register_mode=both port=stream
#pragma HLS INTERFACE mode=axis register_mode=forward port=in
#pragma HLS INTERFACE mode=axis register_mode=reverse port=in
#pragma HLS INTERFACE mode=axis register_mode=off port=in

// M_AXI 突发优化配置
#pragma HLS INTERFACE mode=m_axi port=arr offset=slave bundle=gmem0
#pragma HLS INTERFACE mode=m_axi port=arr offset=direct bundle=gmem0
#pragma HLS INTERFACE mode=m_axi port=arr offset=off bundle=gmem0
#pragma HLS INTERFACE mode=m_axi port=arr addr64=1
#pragma HLS INTERFACE mode=m_axi port=arr latency=100
#pragma HLS INTERFACE mode=m_axi port=arr num_read_outstanding=16  // 提高并发性
#pragma HLS INTERFACE mode=m_axi port=arr num_write_outstanding=16
#pragma HLS INTERFACE mode=m_axi port=arr max_read_burst_length=256  // 增加突发长度
#pragma HLS INTERFACE mode=m_axi port=arr max_write_burst_length=256
#pragma HLS INTERFACE mode=m_axi port=arr bundle=gmem0 channel=0
#pragma HLS INTERFACE mode=m_axi port=arr max_widen_bitwidth=512  // 自动位宽扩展

// S_AXILITE
#pragma HLS INTERFACE mode=s_axilite port=ctrl bundle=control
#pragma HLS INTERFACE mode=s_axilite port=ctrl clock=AXI_clk1
#pragma HLS INTERFACE s_axilite port=return autorestart

// 控制协议
#pragma HLS INTERFACE mode=ap_ctrl_none port=return      // 无控制信号，连续运行
#pragma HLS INTERFACE mode=ap_ctrl_hs port=return        // 握手控制（默认）
#pragma HLS INTERFACE mode=ap_ctrl_hs port=return autorestart  // 完成后自动重启
#pragma HLS INTERFACE mode=ap_ctrl_chain port=return     // Dataflow 的链控制

// 简单接口
#pragma HLS INTERFACE mode=ap_vld register port=out_data
#pragma HLS INTERFACE mode=ap_hs port=in_data
#pragma HLS INTERFACE mode=ap_fifo port=fifo_in
#pragma HLS INTERFACE mode=ap_memory port=array
#pragma HLS INTERFACE mode=ap_none port=simple_in
```

#### 控制协议详情
- **ap_ctrl_none**：无控制信号，内核连续运行。用于流式设计。
- **ap_ctrl_hs**：带 ap_start、ap_done、ap_idle、ap_ready 的标准握手。大多数设计的默认设置。
- **ap_ctrl_chain**：Dataflow 区域的链控制，启用任务级流水线。
- **autorestart**：内核完成后自动重启，无需软件干预。

#### M_AXI 突发优化提示
- 增加 `max_read_burst_length` 和 `max_write_burst_length` 到 64/128/256 以提高突发传输效率
- 增加 `num_read_outstanding` 和 `num_write_outstanding` 到 16/32 以支持更多并发请求
- 使用 `bundle` 参数将不同接口分配到独立 AXI 端口以实现并行访问
- 使用 `max_widen_bitwidth` 自动扩展数据位宽以提高总线利用率

### LATENCY
```cpp
#pragma HLS LATENCY min=10 max=100
#pragma HLS LATENCY max=50
```

### PERFORMANCE
```cpp
#pragma HLS PERFORMANCE target_ti=1  // 目标启动间隔（周期）
#pragma HLS PERFORMANCE target_ti=16.7ms  // 支持时间单位：ms/us/ns
#pragma HLS PERFORMANCE target_tl=1000 // 目标延迟（周期）
#pragma HLS PERFORMANCE target_ti=1 loop=compute_loop
```

### ALLOCATION
```cpp
#pragma HLS ALLOCATION function instances=func_name limit=2
#pragma HLS ALLOCATION operation instances=mul limit=256  // 最多 256 个乘法器
#pragma HLS ALLOCATION operation instances=add limit=128  // 最多 128 个加法器
```

### BIND_OP
```cpp
#pragma HLS BIND_OP variable=c op=mul impl=dsp latency=3
#pragma HLS BIND_OP variable=temp op=add impl=fabric
#pragma HLS BIND_OP variable=result op=fma impl=dsp
```

### BIND_STORAGE
```cpp
#pragma HLS BIND_STORAGE variable=buffer type=RAM_1P impl=bram
#pragma HLS BIND_STORAGE variable=coeffs type=ROM_1P impl=lutram
#pragma HLS BIND_STORAGE variable=big_array type=RAM_2P impl=uram
```

### ALIAS
```cpp
#pragma HLS ALIAS ports=ptr0,ptr1,ptr2 distance=1024
#pragma HLS ALIAS ports=ptr0,ptr1,ptr2 offset=0,1024,2048
```

### CACHE
```cpp
#pragma HLS CACHE port=read_ptr lines=4 depth=32
#pragma HLS CACHE port=read_ptr lines=4 depth=32 ports=3 l2_lines=16
```

### STABLE
```cpp
#pragma HLS STABLE variable=config_reg
#pragma HLS STABLE variable=config_data off
```

### RESET
```cpp
#pragma HLS RESET variable=my_reg
#pragma HLS RESET variable=state_reg off
```

### EXPRESSION_BALANCE
```cpp
#pragma HLS EXPRESSION_BALANCE
#pragma HLS EXPRESSION_BALANCE off
```

### OCCURRENCE
```cpp
#pragma HLS OCCURRENCE cycle=4
#pragma HLS OCCURRENCE off
```

### DEPENDENCE
```cpp
#pragma HLS DEPENDENCE variable=arr type=inter distance=4
#pragma HLS DEPENDENCE variable=arr type=intra false
```

## 数据类型
### 标准 C/C++ 类型
```cpp
// 有符号类型
char, short, int, long, long long

// 无符号类型
unsigned char, unsigned short, unsigned int, unsigned long, unsigned long long

// 精确宽度类型（需要 #include <stdint.h>）
int8_t, int16_t, int32_t, int64_t
uint8_t, uint16_t, uint32_t, uint64_t

// 浮点类型
float, double  // 部分 IEEE-754 兼容
```

### 任意精度整数
```cpp
#include "ap_int.h"

ap_int<32> signed_32bit;      // 有符号 32 位
ap_uint<16> unsigned_16bit;   // 无符号 16 位
ap_int<1024> wide_int;        // 最大 4096 位（需要 AP_INT_MAX_W 定义）

// 覆盖最大宽度
#define AP_INT_MAX_W 4096
#include "ap_int.h"
ap_int<4096> very_wide_var;
```

### 任意精度定点
```cpp
#include "ap_fixed.h"

// ap_fixed<W, I, Q, O, N>
// W: 总字长，I: 整数位数（包括符号位）
// Q: 量化模式，O: 溢出模式，N: 饱和位
ap_fixed<16, 8> q16_8;  // 默认：AP_TRN（截断），AP_WRAP（环绕）

// 指定量化模式
ap_fixed<16, 8, AP_RND> round_plus_inf;           // 向正无穷舍入
ap_fixed<16, 8, AP_RND_ZERO> round_zero;          // 向零舍入
ap_fixed<16, 8, AP_RND_INF> round_inf;            // 向无穷舍入
ap_fixed<16, 8, AP_RND_CONV> round_conv;          // 收敛舍入
ap_fixed<16, 8, AP_TRN_ZERO> trunc_zero;          // 截断到零

// 指定溢出模式
ap_fixed<16, 8, AP_RND, AP_SAT> sat_mode;         // 饱和
ap_fixed<16, 8, AP_RND, AP_SAT_SYM> sat_sym;      // 对称饱和
ap_fixed<16, 8, AP_RND, AP_SAT_ZERO> sat_zero;    // 饱和到零
ap_fixed<16, 8, AP_RND, AP_WRAP_SM> wrap_sm;      // 符号幅度环绕

// 无符号定点
ap_ufixed<16, 8> unsigned_fixed;
```

### 任意精度浮点
```cpp
#include "ap_float.h"

// ap_float<W, E> - W: 总位宽，E: 指数位宽
ap_float<32, 8> fp32;    // 等价于 float
ap_float<64, 11> fp64;   // 等价于 double
ap_float<16, 5> fp16;    // 等价于 half
ap_float<16, 8> bf16;    // 等价于 bfloat16
ap_float<19, 8> tf32;    // 等价于 TensorFloat32
```

### HLS 向量（SIMD）
```cpp
#include "hls_vector.h"

hls::vector<float, 4> vec4;  // 4 元素浮点向量
typedef hls::vector<int, 8> t_int8Vec;

void processVec(hls::stream<t_int8Vec> &in, hls::stream<t_int8Vec> &out) {
    #pragma HLS PIPELINE II=1
    t_int8Vec a = in.read();
    t_int8Vec b = in.read();
    t_int8Vec c = a * b;  // SIMD 并行操作
    out.write(c);
}
```

### 突发 Maxi 接口类型
用于优化 AXI 突发访问，自动处理突发传输对齐和长度：
```cpp
#include "hls_burst_maxi.h"

// 定义 burst_maxi 接口
hls::burst_maxi<int> mem_port;

// 函数参数示例
void dut(hls::burst_maxi<int> A, hls::burst_maxi<int> B);
```
- 仅在 C 仿真模型中有效，设计和测试平台必须存储在单独文件中
- 自动优化突发传输效率，无需手动管理地址对齐

## 综合报告分析
### 关键指标
#### 时序报告
- **时钟周期**：目标时钟周期（ns）
- **时钟不确定性**：时钟抖动和 skew
- **有效周期**：时钟周期 - 不确定性
- **WNS（最差负 Slack）**：最差时序裕量，应 > 0
- **TNS（总负 Slack）**：总时序裕量，应 = 0

#### 性能报告
- **延迟**：执行延迟（周期数）
- **II（启动间隔）**：连续启动操作之间的间隔
- **吞吐量**：吞吐量 = 1/II

#### 资源报告
- **LUT**：查找表使用
- **FF**：触发器使用
- **BRAM**：Block RAM 使用
- **URAM**：Ultra RAM 使用
- **DSP**：DSP slice 使用

### 常用命令
```bash
# 查看综合报告
cat <project_dir>/build/kernel/syn/report/kernel_csynth.rpt

# 查看时序报告
cat <project_dir>/build/kernel/syn/report/kernel_timing.rpt

# 查看资源使用
cat <project_dir>/build/kernel/syn/report/kernel_resource.rpt
```

## 参考示例
`examples/` 目录包含官方 AMD Vitis HLS 参考实现，分为三类：设计教程（端到端应用）、功能教程（特定优化技术）和入门示例（基本功能演示）。当用户需要编码模式、实现示例或最佳实践时，首先阅读相应的示例文件。

### 目录结构
```
examples/
├── Design_Tutorials/              # 端到端应用设计教程
│   └── 02-Beamformer/              # 5G 大规模 MIMO 波束赋形实现
│       ├── reference_files/        # 完整综合文件（源、头、测试平台）
│       ├── project.cfg             # HLS 综合配置文件
│       ├── Makefile                # 综合/仿真构建脚本
│       └── README.md               # 详细教程文档
├── Feature_Tutorials/              # 特定 HLS 功能和优化教程
│   └── 02-Beamformer_Analysis/     # 波束赋形性能分析和优化
│       ├── reference_files        # 优化实现文件
│       ├── project.py             # 项目配置脚本
│       └── README.md               # 优化技术文档
└── Introductory_Examples/          # 基本功能和优化示例
    ├── Array/                      # 数组优化技术（分区、重塑等）
    ├── DSP/                        # DSP 内核实现（FIR、FFT、滤波器）
    ├── Interface/                  # 接口协议示例（AXI、ap_fifo 等）
    ├── Migration/                  # 从先前 HLS 版本的代码迁移指南
    ├── Misc/                       # 各种常见模式
    ├── Modeling/                   # 算法建模最佳实践
    ├── Pipelining/                # 循环和函数流水线及 II 优化示例
    └── Task_level_Parallelism/     # Dataflow 和任务级并行示例
```

### 教程描述
#### 设计教程
| 教程 | 描述 | 关键学习点 |
|------|------|------------|
| **02-Beamformer** | 使用 QR 分解的 5G 大规模 MIMO 波束赋形内核的完整实现 | 完整 HLS 设计流程、数组分区、循环优化、复数算术实现、接口配置 |

#### 功能教程
| 教程 | 描述 | 关键学习点 |
|------|------|------------|
| **02-Beamformer_Analysis** | 波束赋形设计的性能分析和优化 | 设计空间探索、瓶颈识别、性能 vs 资源权衡、高级优化技术 |

#### 入门示例（按类别）
| 类别 | 描述 | 常见用例 |
|------|------|----------|
| **Array** | 数组优化技术包括分区、重塑和内存接口优化 | 处理大数组、内存瓶颈、并行数据访问 |
| **DSP** | 数字信号处理内核实现（FIR 滤波器、FFT、矩阵运算）| 实现信号处理算法、DSP 资源利用优化 |
| **Interface** | 所有接口协议示例（AXI4-Stream、M_AXI、S_AXILITE、ap_fifo、ap_memory）| 配置设计接口、与其他 FPGA 组件集成 |
| **Pipelining** | 循环和函数流水线及 II 优化技术示例 | 实现高吞吐量、最小化启动间隔（II）|
| **Task_level_Parallelism** | Dataflow 架构和任务级并行实现 | 构建多阶段流水线、通过并行执行提高设计吞吐量 |
| **Modeling** | HLS 综合的算法建模最佳实践 | 编写高效映射到硬件的 C/C++ 代码 |
| **Migration** | 不同 Vitis HLS 版本之间的代码迁移指南 | 将现有 HLS 设计移植到更新的工具版本 |

### 官方示例的最佳实践
1. **接口优化**：在输入端口使用 `ARRAY_RESHAPE` 以最大化内存带宽
2. **并行访问**：在内部数组上使用 `ARRAY_PARTITION` 以实现完全并行访问
3. **循环优化**：为已知循环边界指定 `loop_tripcount` 以改善优化结果
4. **性能调优**：结合 `PIPELINE II=1` 与部分 `UNROLL` 以平衡性能和资源使用
5. **代码组织**：将复杂操作提取到辅助函数以获得更好的代码组织和优化
6. **可配置设计**：使用编译时参数以实现可配置的展开因子和数组维度
7. **项目结构**：使用标准项目结构，包含单独的源、测试平台和配置文件以实现可重现构建

---

## 不支持的 C/C++ 构造

## 优化策略

### II 优化
1. 识别瓶颈：检查 Schedule Viewer
2. 解决依赖：使用 DEPENDENCE pragma
3. 增加资源：使用 ALLOCATION pragma
4. 调整流水线样式：尝试 flp/frp/stp 选项

### 内存带宽优化
1. 使用 burst_maxi 接口进行高效突发访问
2. 增加 max_read/write_burst_length 到 64/128/256
3. 增加 num_read/write_outstanding 到 16/32
4. 使用 ARRAY_PARTITION 实现并行访问

### 资源平衡
1. DSP vs Fabric：BIND_OP 选择实现
2. BRAM vs URAM：BIND_STORAGE 选择内存类型
3. Area vs Performance：ALLOCATION 限制资源使用

## Vitis 内核流程

### 流程目标差异
- `flow_target=vitis`：生成 Vitis 加速内核（.xo）
- `flow_target=vivado`：生成 Vivado IP Catalog IP

### Vitis 内核要求
- 顶层函数必须使用 `extern "C"` 声明
- 接口必须使用 m_axi 或 axis 协议
- 支持 XRT（Xilinx Runtime）管理

### 打包配置
```ini
[hls]
syn.file=kernel.cpp
syn.top=kernel_top
flow_target=vitis

package.output_format=xo
package.vendor=xilinx.com
package.library=kernel
package.version=1.0
```

## 不支持的 C/C++ 构造
### 系统调用
```cpp
// 不可综合
printf(), fprintf(), getc(), time(), sleep()

// 解决方案：使用 __SYNTHESIS__ 宏排除
#ifndef __SYNTHESIS__
    printf("Debug: %d\n", value);
#endif
```

### 动态内存
```cpp
// 不可综合
malloc(), alloc(), free(), new, delete

// 解决方案：使用固定大小数组
#ifdef NO_SYNTH
    int* arr = malloc(64 * sizeof(int));
#else
    int _arr[64];
    int* arr = &_arr[0];
#endif
```

### 递归函数
```cpp
// 不支持直接递归
unsigned foo(unsigned n) {
    if (n == 0) return 1;
    return foo(n-1);  // 错误！
}

// 解决方案：使用模板实现尾递归
template<int N>
struct fib {
    static int compute() { return fib<N-1>::compute() + fib<N-2>::compute(); }
};
template<>
struct fib<0> { static int compute() { return 0; } };
template<>
struct fib<1> { static int compute() { return 1; } };
```