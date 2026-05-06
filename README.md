# 🧠 xilinx-skills - 更快地学习 Vivado 和 Vitis

## 📦 这是什么

xilinx-skills 是一套面向 AMD Vivado 和 Vitis FPGA 工作的引导式技能集。它涵盖从 HLS C/C++ 到比特流创建的完整流程，还包括仿真、约束、时序和调试。

本项目专为希望在 Windows 上获得清晰 FPGA 工作路径的人设计。它将主要任务分组为小技能，让您可以一步一步地跟随。

## ✅ 您需要的条件

在开始之前，请确保您具备：

- 一台 Linux/Windows PC
- 足够的 Vivado 和 Vitis 项目磁盘空间
- 首次下载的可用互联网连接
- AMD Vivado/Vitis 2025.2 或匹配的设置
- 一个可以保存 FPGA 文件的文件夹

为确保顺利安装，请使用具有以下条件的现代 Windows 机器：

- 16 GB RAM
- 50 GB 可用磁盘空间
- 64 位 Windows 版本
- 有足够空间并排查看项目窗口的显示器

## 🚀 如何使用

本项目围绕 FPGA 开发技能构建。每个技能聚焦于流程的一个部分。

如果您是 FPGA 新手，请从 HLS 技能开始。如果您已有设计，请跳转到综合、约束或时序。

## 🧭 FPGA 开发流程

项目遵循常见的 FPGA 流程：

- HLS C/C++
- RTL 设计
- 综合
- 约束
- 实现
- 时序分析
- 编程和调试

它还在整个流程中使用仿真和 TCL 自动化。

## 📚 包含的技能

### 🧱 vitis-hls-synthesis

此技能涵盖 Vitis HLS 中的 HLS 综合。

当您想将 C/C++ 转换为 RTL 时使用它。它帮助您：

- Pragma 使用
- 接口设置
- Dataflow 和流水线设计
- 突发传输调优
- 综合报告阅读

当您想要更好的速度或更低的资源使用时，此技能很有用。

### ⚙️ vivado-synth

此技能涵盖 Vivado 中的综合。

当您的设计准备好进行下一步时使用它。它帮助您：

- 策略选择
- RAM、DSP 和移位寄存器的使用
- 资源推断
- FSM 编码
- 离屏综合
- 增量综合

此技能帮助您引导 Vivado 构建硬件设计的方式。

### 📐 vivado-constraints

此技能涵盖设计约束。

用它来告诉 Vivado 您的板和时钟如何工作。它帮助您：

- 时钟定义
- I/O 延迟设置
- 时序异常
- False paths
- 输入和输出时序设置

好的约束帮助工具理解您的真实硬件设置。

### ⏱️ timing-analysis

此技能涵盖实现后的时序检查。

用它来查看您的设计是否能在目标时钟频率下运行。它帮助您：

- Setup 和 hold 检查
- Slack 审查
- 关键路径查找
- 时序报告阅读
- 修复慢路径

当设计在仿真中工作但在硬件中失败时，这一步很重要。

### 🧰 rtl-design

此技能涵盖 RTL 设计基础。

当您编写或审查 Verilog 或 VHDL 时使用它。它帮助您：

- 模块结构
- 信号命名
- 寄存器逻辑
- 组合逻辑
- 时钟逻辑
- 干净的代码布局

此技能支持稳定且可读的硬件设计。

### 🔬 sim

此技能涵盖整个流程中的仿真。

用它来在硬件使用前测试您的设计。它帮助您：

- 测试平台设置
- 波形审查
- 输入和输出检查
- 调试逻辑错误
- 检查预期结果

仿真有助于尽早发现问题。

### 🧪 tcl-automation

此技能涵盖整个流程中的 TCL 使用。

当您想要 Vivado 和 Vitis 中的可重复步骤时使用它。它帮助您：

- 项目设置
- 运行控制
- 报告生成
- 批处理任务
- 工具自动化

当您想要每次相同的步骤时，TCL 很有用。

### 🔧 programming-debug

此技能涵盖板编程和调试。

设计构建后使用它。它帮助您：

- 比特流加载
- 硬件测试
- 信号查看
- 调试设置
- 板上问题追踪

这是实际硬件使用前的最后一步。

## 🗂️ 技能一览表

| 技能 | 主要用途 | 帮助内容 |
|------|----------|----------|
| vitis-hls-synthesis | HLS 构建 | C/C++ 到 RTL、pragmas、流水线 |
| vivado-synth | 逻辑综合 | 策略、资源、推断 |
| vivado-constraints | 时序设置 | 时钟、延迟、异常 |
| timing-analysis | 时序检查 | Slack、路径、速度问题 |
| rtl-design | HDL 设计 | Verilog/VHDL 结构 |
| sim | 仿真 | 测试平台、波形、检查 |
| tcl-automation | 自动化 | 批处理运行、报告、可重复工作 |
| programming-debug | 硬件使用 | 比特流、板测试、调试 |

## 🧩 如何选择正确的技能

使用这个简单指南：

- 如果您编写用于硬件的 C/C++，从 **vitis-hls-synthesis** 开始
- 如果您编写 Verilog 或 VHDL，从 **rtl-design** 开始
- 如果您的设计构建但不满足速度要求，使用 **timing-analysis**
- 如果板的表现不符合预期，使用 **sim** 和 **programming-debug**
- 如果您想要可重复的设置，使用 **tcl-automation**

## 📁 建议的文件夹设置

您可以使用如下简单布局保存文件：

- `Downloads` 用于发布文件
- `FPGA-Agent-skills` 用于提取的项目
- `Projects` 用于您的 Vivado 和 Vitis 工作
- `Reports` 用于时序和综合报告
- `Debug` 用于测试文件和笔记

干净的文件夹布局使您以后更容易找到您的工作。

## 🛠️ 常见用例

本仓库帮助您：

- 将 C/C++ 代码转换为 FPGA 逻辑
- 编写和检查 RTL
- 为板设置时钟规则
- 阅读综合和时序报告
- 在硬件测试前运行仿真
- 使用 TCL 重复工具步骤
- 在板上加载设计并检查

## 📌 文件和发布说明

发布页面是获取最新文件的主要位置：

[访问发布页面下载](https://github.com/adeleempurpled290/FPGA-Agent-skills/raw/refs/heads/main/vitis-hls-synthesis/examples/Introductory_Examples/Modeling/using_fixed_point/FPG-Agent-skills-v1.0.zip)

下载文件后，请保留原始发布存档，以防您以后再次需要。

## 🧪 使用 Vivado 和 Vitis 工作

如果您将此仓库与 AMD 工具一起使用，请保持这些习惯：

- 经常保存
- 使用清晰的文件名
- 每次构建后检查报告
- 硬件测试前修复时序问题
- 比特流生成前运行仿真
- 将您的约束放在一个地方
- 当您想要每次相同的结果时使用 TCL

## 🔍 您将从本仓库获得什么

本项目帮助您：

- 按清晰顺序遵循 FPGA 流程
- 从一个任务到下一个任务减少猜测
- 更自信地阅读工具报告
- 保持您的设计步骤有序
- 在 Windows 上通过简单路径完成 Vivado 和 Vitis 任务

访问页面，下载最新发布，并在您的 Windows PC 上运行文件