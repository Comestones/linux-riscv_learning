# X10 的 Vivado 工程重建与实测记录

使用 Vivado 2025.1，顶层为 `fpga`，器件为 `xcku035-fbva676-2-e`。工程以当前目录里的上游 Makefile 为清单。脚本自己定位相邻的 `verilog-ethernet/`，兼容 Windows 将 `lib/eth` 检出为文本占位的情况，并调用上游 Tcl 生成两个收发器 IP。[创建脚本](create_project.tcl)

## 打开或重建

从仓库根目录启动时，将 Vivado MCP 的 `working_dir` 设为本仓库的 `ethernet-x10` 目录。以下 Tcl 从该目录的空 Vivado 会话执行。已有工程走打开分支，新工作副本走创建分支。

```tcl
if {[file exists build/exanic_x10/exanic_x10.xpr]} {
    open_project build/exanic_x10/exanic_x10.xpr
} else {
    source ./create_project.tcl
}
get_property PART [current_project]
get_property TOP [get_filesets sources_1]
get_ips
```

若已有展开的 RTL 直接使用。新打开的工程在 Tcl 中依次执行下列命令，或从 GUI 选择 **RTL Analysis → Open Elaborated Design**，再运行检查脚本。MCP 长调用超时时先查 `vivado_status`，等当前命令结束再决定是否重跑。

```tcl
synth_design -rtl -name rtl_1 -top fpga -part xcku035-fbva676-2-e
source ./inspect_design.tcl
```

脚本将层次、端口、IP、编译顺序写入本机的 `reports/`。保留旧报告原有的路径和日期，复现实验时另存需要对比的历史报告，再生成新报告。[报告脚本](inspect_design.tcl)

## 已取得的记录

| 日期与平台 | 实际结果 | 可以据此判断什么 |
| --- | --- | --- |
| 2026-11-11 · Windows | MCP 驱动 Vivado 2025.1 完成 RTL 展开，退出码 0，约 306 秒。43 个上游 RTL 文件、4 个约束文件、2 个 GT Wizard IP，26 个顶层端口位、28,882 个层次单元、0 个黑盒。 | 工程与源码清单可以展开。当次有 2,894 个 warning、0 个 critical warning、0 个 error，警告仍需按硬件用途审阅。 |
| 2026-11-19 · Ubuntu | 修复 `en_US.UTF-8` 并重新生成器件清单后确认 162 行，可查询该器件。XSim 2025.1（SW Build 6140274）运行 `xsim smoke_sim -runall`，输出 `XSIM_SMOKE_PASS`，在 1 ns 正常结束。 | Linux 仿真器可运行最小用例。X10 的 UDP 回包由单独的 pytest 验收。[运行步骤](udp-verification.md) |
| 2026-11-20 · Windows 目录迁移复核 | Vivado 2025.1 只读打开迁移后的 XPR，逐一匹配 Makefile 里的 43 个 RTL 文件和 4 个约束输入，确认 2 个 IP、顶层 `fpga` 和预期器件。 | 新目录中的工程能找到全部设计输入。该检查到工程打开和文件解析为止。 |
| 2026-12-09 · Ubuntu | 完成 X10 综合与布局布线，WNS +1.762 ns，WHS +0.030 ns。 | 当前约束下建立与保持检查通过。CDC 待复核条目及关键路径已记入[学习日志](log.md#布线后最差的两条路径在哪里)。 |

Linux 学习机可用 `source "$HOME/tools/Xilinx/2025.1/Vivado/settings64.sh"` 加载当时的安装环境。若选做跨平台 MCP 复现，独立配置 Linux 的 Vivado 可执行文件，先保存 `version -short` 和 `expr {6 * 7}` 的实际返回，再按本页在 Linux 重建工程。

## 下一步看哪些信号与报告

1. 从板级时钟和收发器沿实例端口向下走，记录每个时钟的来源、复位、驱动对象。业务时钟的来源可从顶层的 `clk_156mhz_int` 赋值追到端口 1 TX 时钟。对照每个 FIFO 两侧的实际连线判断是否跨时钟域。[固定版本的顶层 RTL](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/rtl/fpga.v)
2. 跑实现时，核对约束覆盖、CDC、关键路径、布局布线后的建立与保持余量及资源。在时序或 lint 报告出现明确问题时，可选用 Ross 的 multi-violation 例子练习“找到原因、修改、复查报告”。原笔记所用 Ross 资料以 2026.1 为基线，运行具体 Skill 前核对 2025.1 的适配情况。[Ross 官方 Vivado 示例](https://github.com/Xilinx/ross-ai-assistant#vivado)
3. 使用 X10 实板时，对照板卡的引脚和电平，把 ILA 信号与仿真中的同一笔事务对齐。UART 扩展的四条 GPIO 在原 XDC 中以 `LVCMOS18` 注释，接线前需查实板连接器电压。[固定版本的板级约束](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/fpga.xdc)

## 第五阶段实验计划

5.1 从上一阶段 GTKWave 中的 `wr_ptr_reg` 追回业务时钟，再沿 SFP 1 的收帧路径找出跨域 FIFO。5.2 用布线后报告验收时序。两步的实测结果见上表，5.3 留待有板卡时用同一组 UDP 请求复核。[阶段 4.2 的仿真读数](log.md#udp-目的端口过滤实测)

### 5.1 追三个 FIFO 的时钟并查 CDC

1. 从 `fpga.v` 的 `assign clk_156mhz_int = sfp_1_tx_clk_int` 开始，同时追 `rst_156mhz_int`。向上找到收发器的 TX、RX 用户时钟输出，向下找到 `core_inst.clk` 和 MAC 的 `logic_clk`、`tx_clk`、`rx_clk`。为每个时钟写下来源和配套复位。阶段 4 的测试台为这些时钟各生成了 6.4 ns 周期的激励，板上的时钟关系要由板级接线和 Vivado 报告核对。[时钟与复位赋值](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga.v#L200) · [GT 用户时钟](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/eth_xcvr_phy_wrapper.v#L145) · [MAC 接线](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L335)
2. 沿 RTL 填下表，再在 Vivado 综合后的 **Schematic** 和时钟报告里补上实际时钟名与周期。板级 XDC 给 `clk_100mhz_p` 的周期是 10 ns，给 `sfp_mgt_refclk_p` 的是 6.206 ns，后者是 GT 参考时钟。分别记录参考时钟和 GT 产生的用户时钟。[板级时钟约束](verilog-ethernet/example/ExaNIC_X10/fpga/fpga.xdc#L71)

| 实例 | 写端 → 读端（源码预测） | 要用报告核对什么 |
| --- | --- | --- |
| MAC 的 `rx_fifo` | `rx_clk → logic_clk` | 从端口 1 RX 用户时钟进入以 TX 用户时钟驱动的业务域。沿一组 FIFO 指针找到接收域的同步寄存器。 [RX FIFO 接线](verilog-ethernet/rtl/eth_mac_10g_fifo.v#L454) |
| MAC 的 `tx_fifo` | `logic_clk → tx_clk` | 本板端口 1 的两端都接到同一个 TX 时钟源，核对工具在两端识别的时钟。 [TX FIFO 接线](verilog-ethernet/rtl/eth_mac_10g_fifo.v#L402) |
| 回显 `udp_payload_fifo` | `clk → clk` | 实例只有一个业务时钟，阶段 4 看到的 8 次写入都在这一域。 [载荷 FIFO 接线](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L584) |

3. 按本页“打开或重建”打开当前提交的工程，从 `ethernet-x10/` 的 Vivado 2025.1 Tcl Console 执行。首次综合运行下面三行，看到 `synth_design Complete!` 后再打开结果。已有与当前源码一致的完整 run 可直接 `open_run`。综合或实现失败时，从该 run 的日志记下第一条错误。

```tcl
launch_runs synth_1
wait_on_runs synth_1
get_property STATUS [get_runs synth_1]
```

```tcl
open_run synth_1
file mkdir reports/phase5
report_clocks -file reports/phase5/clocks.rpt
report_clock_interaction -file reports/phase5/clock_interaction.rpt
report_cdc -details -file reports/phase5/cdc.rpt
```

**5.1 验收。** 把三行 FIFO 的写域、读域和复位记入学习日志。用 `clocks.rpt` 核对周期，用 `clock_interaction.rpt` 核对 RX 与业务时钟的关系。在 RX FIFO 的综合网表中选一个跨域指针，写出源寄存器、目的域第一级同步寄存器和约束，对照 CDC 报告解释该路径的检查结果。保留尚未解释的 Warning/Critical 条目和实例名。[异步 FIFO 的指针约束](verilog-ethernet/lib/axis/syn/vivado/axis_async_fifo.tcl#L70) · [AMD 的 CDC 报告说明](https://docs.amd.com/r/2025.1-English/ug835-vivado-tcl-commands/report_cdc)

### 5.2 用布线后报告验收时序

在同一工程内关闭当前综合设计，启动布局布线。看到 `route_design Complete!` 后打开实现结果。

```tcl
close_design
launch_runs impl_1 -to_step route_design
wait_on_runs impl_1
get_property STATUS [get_runs impl_1]
```

```tcl
open_run impl_1
report_route_status -file reports/phase5/route_status.rpt
report_timing_summary -delay_type min_max -check_timing_verbose -report_unconstrained -file reports/phase5/timing.rpt
report_utilization -file reports/phase5/utilization.rpt
```

**5.2 验收。** 确认布线完成，记录最差建立余量 WNS、最差保持余量 WHS（单位 ns）、对应起点/终点及其时钟，并摘录 LUT、FF、BRAM 用量。两项余量都 ≥ 0 且目标路径有约束，才把这些路径记为时序通过。若有负余量或无时钟的内部端点，保留报告中的路径和约束名，下一次从这处回查。报告留在本机 `reports/phase5/`，学习日志保存提交号、工具版本和实测数字。[AMD 的时序汇总说明](https://docs.amd.com/r/2025.1-English/ug835-vivado-tcl-commands/report_timing_summary)

### 5.3 有板卡时用抓包和 ILA 对同一笔请求

连接 SFP 1，在业务时钟域给 ILA 选择 `rx_udp_hdr_valid`、`rx_udp_hdr_ready`、`rx_udp_dest_port`、`tx_udp_hdr_valid` 以及回显 FIFO 写端的 valid/ready。若要读两个仅供仿真层次访问的帧计数器，先保留相应调试信号并接入 ILA。生成调试比特流前，复查带探针设计的布线后时序。

主机用 `192.168.1.100:5678`，FPGA 用 `192.168.1.128`。先向 `1234` 发一包并收到回显，让双方学习 ARP。记录此时的计数，在受控链路上抓取 `arp or (udp and host 192.168.1.128)`。依次发送目的端口为 `1235` 的 256 字节倒序载荷和目的端口为 `1234` 的 64 个 `0xA5`，用 UDP 报头握手和目的端口触发 ILA。记录实际抓包观察窗口及收发方向。

**5.3 验收。** 过滤包在抓包窗口内没有回显，ILA 上 FIFO 写入 0 拍。合法包的回包方向为 `1234 → 5678`，64 个字节一致，FIFO 写入 8 拍。将抓包和 ILA 截图按同一笔 UDP 请求配对，若接入了计数器，再核对两包各自的 RX/TX 增量。[阶段 4 的激励与断言](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L184)
