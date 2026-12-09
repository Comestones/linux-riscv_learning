# ExaNIC X10 学习日志

每次学习在本页按日期追加一节，最近一次放在最上面。[工程框架](README.md#工程框架) · [仿真环境与固定依赖](udp-verification.md#在-ubuntu-准备仿真环境)

## 2026-12-09 · 阶段 5.1 与 5.2，时钟域和布线后时序

今天在 Ubuntu 24.04.4 上用 Vivado 2025.1（Build 6140274）完成了 `synth_1` 和 `impl_1` 的布局布线。主仓库提交为 `ad594ef33b`，顶层为 `fpga`，器件为 `xcku035-fbva676-2-e`。

上次中断的综合在 14:17 重新启动。`synth_1/runme.log` 确认综合前的 Tcl 脚本设置了 `general.maxThreads = 1`。这次综合于 14:24 正常结束，汇总为 0 个 error、0 个 critical warning、25 个 warning。随后打开综合网表查看时钟与 CDC，再运行 `impl_1` 到 `route_design`。

### 端口 1 的 RX FIFO 在哪里跨时钟域？

`clocks.rpt` 中，端口 1 接收时钟 `sfp_1_rx_clk_int` 和业务时钟 `clk_156mhz_int` 的周期都是 6.400 ns（156.25 MHz）。业务域取自端口 1 的 TX 用户时钟。MAC 的 `rx_fifo` 在 RX 域写入、在业务域读出。MAC 的 `tx_fifo` 两端都用 TX 用户时钟，回显 `udp_payload_fifo` 的读写也都跟随业务时钟。[板级时钟与复位](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga.v#L200) · [三个 FIFO 的写端和读端](#上次回显-fifo-写了-8-拍板上用的是哪个时钟)

接收数据从 RX 域进入业务域，**读指针沿相反方向返回**，让 RX 写端知道哪些位置已腾空。在 `rx_fifo/fifo_inst` 下，`cdc.rpt` 报告 `rd_ptr_gray_reg_reg[8:0]/C` → `rd_ptr_gray_sync1_reg_reg[8:0]/D` 为 `CDC-6 Warning`，同步深度为 2。对照 RTL 可以看到 RX 时钟连续两拍采样 Gray 码指针。约束脚本给同步级标记 `ASYNC_REG`，限制到第一级的数据路径最大延迟，并约束各位之间的偏斜。[两级同步](verilog-ethernet/lib/axis/rtl/axis_async_fifo.v#L569) · [读指针约束](verilog-ethernet/lib/axis/syn/vivado/axis_async_fifo.tcl#L70)

`clock_interaction.rpt` 中，业务域 → RX 域和反方向各统计了 12 个端点，失败数均为 0。两行的约束都是 `Max Delay Datapath Only`，对应的综合后余量分别为 +6.12 ns 和 +6.11 ns。CDC 报告另有 4 条 `CDC-10 Critical`，来自两个 PHY 的 `serdes_rx_reset_req_reg_reg` 复位请求路径，以及 10 条 `CDC-15 Warning`，涉及 RX FIFO 的 `wr_ptr_sync_commit_reg_reg`。这两组仍待复核。

### 布线后最差的两条路径在哪里？

`route_status.rpt` 中 10,128 条需要布线的网络全部布通，布线错误为 0。`timing.rpt` 的设计状态为 `Routed`。Setup 检查了 12,381 个端点，Hold 检查了 12,334 个端点，失败数均为 0。下表两条路径的发起和捕获时钟都是 `clk_156mhz_int`。

| 检查 | 最差余量 | 起点 | 终点 |
| --- | --- | --- | --- |
| Setup（WNS） | +1.762 ns | `sfp_phy_inst/phy1.eth_xcvr_phy_1/tx_reset_sync_inst/sync_reg_reg[3]/C` | `core_inst/no_match_reg_reg/R` |
| Hold（WHS） | +0.030 ns | `core_inst/udp_complete_inst/udp_64_inst/udp_checksum_gen_64_inst/state_reg_reg[0]/C` | 同一实例下的 `checksum_temp2_reg_reg[9]/D` |

按报告显示精度，端口 2 的 `serdes_tx_data_reg_reg[34]/C` 到收发器 `TXDATA[29]` 的 Hold 余量也是 +0.030 ns。`Check Timing` 中 `no_clock` 和 `unconstrained_internal_endpoints` 均为 0，`Unconstrained Paths` 没有条目。当前约束下，布线后的建立与保持检查均通过。

### 布线后用了多少资源，报告保存在哪里？

`utilization.rpt` 的 `Routed` 结果为 **5,129 个 LUT（2.53%）、5,735 个 FF（1.41%）、8.5 个 Block RAM Tile（1.57%）**。其中 6 个 RAMB36E2 和 5 个 RAMB18E2 折算为 `6 + 5 × 0.5 = 8.5` 个 tile。

三份综合报告和三份布线后报告都已保存到本机 `ethernet-x10/reports/phase5/`。Git 忽略整个报告目录，所以 VS Code 的“源代码管理”会列出学习日志的修改，原始 `.rpt` 留在本机。[Git 忽略规则](../.gitignore#L26) · [报告生成命令](vivado.md#52-用布线后报告验收时序)

**下一步是 5.3 板上验证。** 有 X10 板卡时，用抓包和 ILA 对照发往 `1235` 和 `1234` 的两笔请求，检查板上的 FIFO 写握手能否复现阶段 4.2 仿真中的 0 拍和 8 拍。[5.3 验收步骤](vivado.md#53-有板卡时用抓包和-ila-对同一笔请求)

## 2026-12-07 · 阶段 5.1，端口 1 的时钟域与综合状态

### 上次回显 FIFO 写了 8 拍，板上用的是哪个时钟？

12 月 3 日发往端口 `1234` 的 64 个 `0xA5` 分 8 拍写入 `udp_payload_fifo`。测试台给业务、RX 和 TX 时钟分别设置了 6.4 ns 周期。沿板级接线往回找，`fpga_core.clk` 接到 `clk_156mhz_int`，它直接取自端口 1 的 `sfp_1_tx_clk_int`。业务复位 `rst_156mhz_int` 同样取自 `sfp_1_tx_rst_int`。[上次的写握手](#udp-目的端口过滤实测) · [测试台时钟](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L48) · [板级时钟与复位](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga.v#L200)

| FIFO | 写端时钟 / 复位 | 读端时钟 / 复位 | 从 RTL 接线读到的结果 |
| --- | --- | --- | --- |
| MAC `rx_fifo` | `rx_clk / rx_rst` | `logic_clk / logic_rst` | 收到的帧在这里从端口 1 RX 域进入业务域。[RX FIFO](verilog-ethernet/rtl/eth_mac_10g_fifo.v#L454) |
| MAC `tx_fifo` | `logic_clk / logic_rst` | `tx_clk / tx_rst` | 在端口 1 上，两端都由同一个 TX 用户时钟驱动。[MAC 实例](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L335) · [TX FIFO](verilog-ethernet/rtl/eth_mac_10g_fifo.v#L402) |
| 回显 `udp_payload_fifo` | `clk / rst` | `clk / rst` | 读写共用业务时钟，波形里的 8 次写握手都在这一域。[载荷 FIFO](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L584) |

RX FIFO 的读指针沿相反方向传递。业务域读走数据后更新 Gray 码 `rd_ptr_gray_reg`。RX 写端在自己的时钟上用 `rd_ptr_gray_sync1_reg`、`rd_ptr_gray_sync2_reg` 连续采样两级，再用第二级的值判断 FIFO 是否已满。[读指针更新](verilog-ethernet/lib/axis/rtl/axis_async_fifo.v#L667) · [两级同步](verilog-ethernet/lib/axis/rtl/axis_async_fifo.v#L569) · [写端判满](verilog-ethernet/lib/axis/rtl/axis_async_fifo.v#L264)

### 打开 Vivado 工程后看到综合状态，需要点 Stop Synthesis 吗？

今天 14:50 在 Ubuntu 加载 Vivado 2025.1 环境后，运行 `vivado build/exanic_x10/exanic_x10.xpr`。`ethernet-x10/vivado.jou` 依次记录了 `start_gui`、`open_project` 和 `update_compile_order -fileset sources_1`。最后一项更新源文件的编译顺序。

12 月 4 日 15:08，Codex 为准备 5.1 的报告，在批处理里执行 `launch_runs synth_1 -jobs 1` 启动了综合。该任务的 `runme.log` 最后更新于当天 15:17。今天核对主机进程时，`fpga.vds` 记录的综合进程（PID `400207`）已经退出，运行目录里还留着 `__synthesis_is_running__`。当时只有图形界面会话在运行，可以保持工程打开，无需点 **Stop Synthesis**。

**下次从综合报告接着做。** 5.1 的报告验收仍待完成。重新运行 `synth_1`，成功后用 `open_run synth_1` 打开综合网表。用 `clocks.rpt` 给表里的时钟补上实际名称和周期，用 `clock_interaction.rpt` 查 RX 域与业务域的关系，再到 `cdc.rpt` 找出 RX FIFO 读指针到第一级同步寄存器的规则和级别，对照约束脚本解释结果。[5.1 报告命令与验收](vivado.md#51-追三个-fifo-的时钟并查-cdc) · [读指针约束](verilog-ethernet/lib/axis/syn/vivado/axis_async_fifo.tcl#L67)

## 2026-12-03 · 阶段 4.2，UDP 目的端口过滤

### 两台电脑如何取得同一份实验源码？

从今天起，`ethernet-x10/verilog-ethernet/` 的完整源码随主仓库提交。端口 1 的两个帧计数器和两包自检都在 `example/ExaNIC_X10/fpga/` 下。新机器克隆后直接从这里编译和运行，过去记录中的 `sim/udp-pair/` 是 12 月 2 日实验所用的本地工作树。[帧计数器](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v) · [计数断言](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py) · [运行命令](udp-verification.md#复现-mac-帧计数)

在 Ubuntu 上用普通 `git clone` 检出迁移后的源码，复用已有 Python 环境运行 Icarus。首轮 `RX=2 TX=2`，第二轮 `RX=1 TX=1`，pytest 汇总为 `1 passed`，并生成 `fpga_core.fst`。

### UDP 目的端口过滤实测

阶段 4 第 5 步在主仓库 `b98e9322a2` 的工作区扩展了 `run_test()`。两轮基线仍分别得到 `RX=2 TX=2`、`RX=1 TX=1`。接着沿用同一主机和已有的 ARP 缓存，每发一包都把 MAC 收发计数与上一个检查点比较。[分步复现](udp-verification.md#阶段-4-第-5-步-udp-目的端口过滤) · [两笔请求与断言](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L184)

- [x] **UDP3，目的端口 1235。** 主机发完后，观察窗口从 5894.4 ns 持续到 25894.4 ns。测试台监听 FPGA 端口 1 输出的 `sfp_sink[0]` 队列为空，下一业务时钟下降沿读到累计 `(4, 3)`，这一包的增量为 `RX=1 TX=0`。
- [x] **UDP4，目的端口 1234。** 26534.4 ns 收齐回包，方向为 `192.168.1.128:1234 → 192.168.1.100:5678`，64 个 `0xA5` 逐字节一致。26537.6 ns 读到累计 `(5, 4)`，相对 UDP3 的增量为 `RX=1 TX=1`。

下表取自本次 `fpga_core.fst`。在业务时钟上升沿前看报头和载荷的 valid/ready，在 MAC 接受帧尾的上升沿后读计数器。

| 请求 | UDP 报头握手 | RX 载荷握手 / 回显 FIFO 写握手 | MAC 用户侧接受帧尾 |
| --- | --- | --- | --- |
| UDP3 | 6009.6 ns，`match_cond=0`，`tx_udp_hdr_valid=0` | 32 / 0，6220.8 ns 接受丢弃载荷的末拍 | 6201.6 ns，RX 从 3 加到 4 |
| UDP4 | 26118.4 ns，`match_cond=1`，`tx_udp_hdr_valid=1` | 8 / 8，26176.0 ns 将末拍写入 FIFO | 26156.8 ns，RX 从 4 加到 5。26400.0 ns，TX 从 3 加到 4 |

本次使用 Ubuntu 24.04.4、Python 3.10.22、Icarus Verilog 12.0 和 cocotb 1.7.2。`sim/x10-stage4-step5.log` 记录仿真在 26547.2 ns 结束。提交前在新的构建目录复跑，四轮增量相同，cocotb 汇总为 `TESTS=1 PASS=1 FAIL=0 SKIP=0`，pytest 为 `1 passed`，退出码为 `0`。按实验指南运行时，波形位于测试文件旁的 `sim_build/test_fpga_core/fpga_core.fst`。

### 端口和波形问答

**目的端口 1234、1235 指主机还是 FPGA？** 看这一包发给谁。请求里主机的源端口是 `5678`，目的 IP 是 FPGA 的 `192.168.1.128`。回包时地址和端口互换，主机在 `5678` 收到回显。[主机构造请求](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L113) · [FPGA 填回包端口](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L287)

```mermaid
sequenceDiagram
    participant H as 主机 192.168.1.100
    participant F as FPGA 192.168.1.128
    H->>F: UDP3　5678 → 1235
    Note over F: MAC 收到帧，回显逻辑丢弃载荷
    H->>F: UDP4　5678 → 1234
    F-->>H: 回显　1234 → 5678，64 字节
```

**SFP 1 和以太网是什么关系？** SFP 是 Small Form-factor Pluggable，即小型可插拔收发模块的规格。X10 的第 1 个 SFP+ 插槽可以插光模块接光纤，也可以接直连铜缆。换到实板，这两笔请求会走同一个 10G 以太网接口，经 PHY 到 MAC，协议栈拆出 UDP 头后才检查目的端口。仿真里的 `sfp_source[0]` 直接从端口 1 的 XGMII 向 MAC 送帧。[板卡规格，第 2 页](https://www.phitech.com.tw/file/Exablaze/ExaNIC_X10_Datasheet.pdf#page=2) · [测试台接入点](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L56)

**FIFO 写了几次，为什么 GTKWave 显示的是 `040`？** 在 `fpga_core → udp_payload_fifo` 加入 `wr_ptr_reg`、`clk`、`s_axis_tvalid`、`s_axis_tready`。本次每有一个上升沿接受数据，写指针就加一。前两包各有 256 字节，每拍 8 字节，各写 32 拍，所以 UDP3 开始时指针已是十进制 64，按十六进制显示为 `040`。UDP3 结束仍是 `040`，这包写了 0 次。截图中红线在 26171.110 ns，UDP4 的指针是 `047`。末拍已经有效，到 26176.0 ns 的上升沿才从 `047` 变到 `048`。这一包的增量是 `0x048 - 0x040 = 8`。[FIFO 写握手](verilog-ethernet/lib/axis/rtl/axis_fifo.v#L310) · [写指针加一](verilog-ethernet/lib/axis/rtl/axis_fifo.v#L337)

**为什么放大 5.9–6.3 µs 和 26.1–26.2 µs？代码在哪里对应？** 先用日志定位请求，再在波形中找报头和载荷的握手。5635.2 ns 时测试台将 UDP3 入队，发完后 `sfp_source[0].wait()` 返回，开始计时。第一个放大区间能看到 UDP3 的报头和载荷末拍。代码里的 `Timer(20, units="us")` 是检查端口有没有输出的完整观察期。计时结束后，`read_counts()` 再等一个下降沿，25897.6 ns 才发 UDP4。它从 26131.2 ns 开始写 FIFO，业务时钟周期为 6.4 ns，第八拍在 `26131.2 + 7 × 6.4 = 26176.0 ns`，所以第二个放大区间能看全 8 拍。[业务时钟](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L48) · [等待窗口与下一包](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L187)

**如果把 FPGA 的比较值改成 1235，会怎样？** 按现有代码推演，原测试的第一包仍发往 `1234`，MAC 收帧数会加一，回显 FIFO 写入 0 拍。发送侧没有回包需要查询主机 MAC，测试台打印 `receive ARP request` 后会在第一次没有超时的 `recv()` 等待，后续三包也走不到。如果要验证监听 `1235` 的设计，测试台的正例要发往 `1235`、负例要发往 `1234`，日志里的端口号也要随激励更新。此时预计四轮 RX/TX 增量仍依次为 `(2, 2)`、`(1, 1)`、`(1, 0)`、`(1, 1)`。[RTL 比较条件](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L256) · [第一轮等待 ARP](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L121)

**今天的体会。** 我需要把测试台发的包、FPGA 匹配的端口和断言期待的结果对应起来。正例要检查 FPGA 把哪些字节回给了谁。负例要故意发到另一个端口，既确认 MAC 确实收到了请求，也确认载荷没写进 FIFO，观察期内没有发出帧。把同一包在激励、RTL、波形和断言里都对上，实验才形成逻辑闭环。

下次沿端口 1 的 RX FIFO 从写时钟追到读时钟，把今天看到的业务时钟和板上的收发时钟对应起来。[第五阶段实验计划](vivado.md#第五阶段实验计划)

## 2026-12-02 · 阶段 4.1，端口 1 的 MAC 帧计数

今天在 Ubuntu 的 `sim/udp-pair` 工作副本中，给 `fpga_core` 的 MAC 用户侧加了两个 32 位寄存器。`rx_frame_count` 统计 MAC 交给协议栈的帧，`tx_frame_count` 统计协议栈交给 MAC 的帧。在业务时钟 `clk` 的上升沿，`rst` 有效时两者清零。其余周期，两条通路各自检查 `tvalid && tready && tlast`，接受末拍就加一。两个独立的 `if` 允许收、发在同一拍分别计数。[RTL 和 cocotb 改动](patches/phase-4.1-mac-frame-count.patch)

### 端口 1 的六个帧尾

在 GTKWave 的 `fpga_core` 层查看 `clk`、收发两组 `tvalid`、`tready`、`tlast` 和两个计数器。下表按 FPGA 的方向记录。每行对应一个上升沿，该方向的三个握手信号在沿前都为 `1`，最后两列是沿后的累计帧数。

| 轮次 | `clk` 上升沿 | FPGA 接受的帧尾 | RX 累计 | TX 累计 |
| --- | --- | --- | ---: | ---: |
| 第一轮 | 691.2 ns | RX，主机发来的 UDP 请求 | 1 | 0 |
| 第一轮 | 3494.4 ns | TX，FPGA 广播的 ARP 请求 | 1 | 1 |
| 第一轮 | 3769.6 ns | RX，主机返回的 ARP 应答 | 2 | 1 |
| 第一轮 | 4089.6 ns | TX，FPGA 发出的 UDP 回包 | 2 | 2 |
| 第二轮 | 4947.2 ns | RX，同一主机的第二个 UDP 请求 | 3 | 2 |
| 第二轮 | 5344.0 ns | TX，ARP 缓存命中后的 UDP 回包 | 3 | 3 |

**为什么最后一次加一在 5344.0 ns，日志却在 5635.2 ns 才打印？** 前者是 MAC 用户侧接受发送末拍的时刻。测试台在 5632.0 ns 从 XGMII 收齐第二个回包、核对倒序的 256 字节载荷，随后 `read_counts()` 在 `clk` 的下降沿读取已更新的寄存器。测试先检查复位值 `(0, 0)`，再对相邻两次读数做减法。`sim/x10-stage4.log` 在 4380.8 ns 打印 `UDP1 frame delta RX=2 TX=2`，在 5635.2 ns 打印 `UDP2 frame delta RX=1 TX=1`。

本次使用 Python 3.10.22、Icarus Verilog 12.0 和 cocotb 1.7.2。用例在 5644.8 ns 结束，cocotb 汇总为 `TESTS=1 PASS=1 FAIL=0 SKIP=0`，pytest 为 `1 passed in 4.21s`。在固定提交的新工作副本上应用补丁后复跑，两轮增量一致，pytest 退出码为 `0`。[生成日志与波形的命令](udp-verification.md#复现-mac-帧计数)

### 日志里的发送方向和警告

**第一条 `TX frame` 对应哪个计数器？** 128.0 ns 的日志由测试台的 `sfp_1_rxd` 发送模型打印。主机从 `192.168.1.100:5678` 发往 FPGA 的 `192.168.1.128:1234`，因此它对应表中第一笔 RX。要改发送数据，可在 `test_fpga_core.py` 的 `run_test()` 中找到 `payload`。本次第一包从 `00` 递增到 `ff`，第二包用 `payload[::-1]` 倒序。`XgmiiFrame.from_payload()` 为组好的以太网帧添加前导码、帧起始定界符和帧校验序列。

**为什么有 `ERROR` 前缀，计数断言仍然通过？** `cocotb-test` 将子进程的标准错误流按 `ERROR` 级别逐行记录。与原始基线对照，两次都有 18 条 Icarus 端口位宽警告和一条 `pytest-split` 旧钩子提示。例如 `udp_payload_fifo` 的 `.s_axis_tid(0)` 把 32 位的零接到 8 位端口，截去高 24 位后仍为零，该实例也设置了 `ID_ENABLE=0`。这次验收依据是两轮回包和计数断言、上表的六个握手沿，以及最终的测试汇总。

## 2026-12-01 · 第三阶段通过，FIFO 在哪个上升沿交付末拍？

上一阶段在 XGMII 端口核对了整个 UDP 回包。这次沿 `fpga_core` 找到暂存 UDP 载荷的 `udp_payload_fifo`，再用同一个 `axis_fifo` 模块做单元仿真。它与 X10 载荷通路都采用 64 位数据、8 位字节掩码和普通 FIFO 模式（`FRAME_FIFO=0`）。单元测试直接控制 FIFO 输出端的接收节奏，可以看清最后几个字节在哪个上升沿交付。[X10 载荷 FIFO 实例](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L557-L590)

### 波形是怎样跑出来的？

从主仓库根目录开始，沿用前两个阶段的 Ubuntu 仿真环境。cocotb 在输入端先依次发送长度为 1 到 32 字节的载荷，图中取第 13 笔。`run_test_002` 在接收端循环执行“三个周期暂停，一个周期放行”。Icarus 运行 RTL，`WAVES=1` 将波形写到当前测试目录的 `axis_fifo.fst`。[环境准备](udp-verification.md#在-ubuntu-准备仿真环境) · [测试平台的时钟与收发端](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/lib/axis/tb/axis_fifo/test_axis_fifo.py#L42-L62) · [暂停序列与载荷长度](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/lib/axis/tb/axis_fifo/test_axis_fifo.py#L403-L424)

```bash
cd ethernet-x10
source sim/.venv/bin/activate
cd verilog-ethernet/lib/axis/tb/axis_fifo
make -B sim SIM=icarus WAVES=1 TESTCASE=run_test_002 \
    PARAM_DATA_WIDTH=64 PARAM_FRAME_FIFO=0 SIM_BUILD=sim_build/stage3
gtkwave axis_fifo.fst
```

在 GTKWave 左侧选中 `axis_fifo`，加入 `clk`、`m_axis_tvalid`、`m_axis_tready`、`m_axis_tlast`、`m_axis_tkeep`、`m_axis_tdata`，放大到 720–800 ns。用例汇总为 `TESTS=1 PASS=1 FAIL=0 SKIP=0`。接收端在 780 ns 打印了这笔 13 字节的 `RX frame`。

### 13 字节载荷的末拍

![13 字节载荷的 FIFO 输出波形。橙色标出三个等待沿，绿色标出 780 ns 的接收沿。](figures/fifo-tail-13bytes.png)

按每个上升沿**到来前**的电平读数。下表中 `tdata` 和 `tkeep` 均为十六进制。

| 上升沿 | `tvalid` | `tready` | `tlast` | `tkeep` | `tdata` | 本次交付 |
| --- | --- | --- | --- | --- | --- | --- |
| 740 ns | 1 | 1 | 0 | `FF` | `0706050403020100` | 前 8 字节，`00` 到 `07`。 |
| 750、760、770 ns | 1 | 0 | 1 | `1F` | `0000000C0B0A0908` | 三个沿都在等，交付 0 字节。 |
| **780 ns** | **1** | **1** | **1** | `1F` | `0000000C0B0A0908` | **末尾 5 字节，`08` 到 `0C`。** |

**这里的“停顿”指什么？为什么末拍只算一次？** 740 ns 上升沿过后，FIFO 摆出末拍，接收端将 `tready` 拉低。时钟继续运行，FIFO 在三个等待沿保持 `tvalid`、`tlast`、`tdata` 和 `tkeep`。到 770 ns 的上升沿过后，接收端才重新拉高 `tready`。这笔载荷只有 780 ns 的上升沿同时采到 `tvalid && tready && tlast`，所以包尾只交付一次。实际电路里，下游缓冲区暂时装不下新数据时也可以这样施加背压。[Arm AXI-Stream 规范 §2.2](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c#page=18)

### 阅读时提出的问题

**既然 `s_axis_*` 接收数据、`m_axis_*` 输出数据，为什么 `m_axis_tready` 是 FIFO 的输入？** 接口名称描述载荷流向。每一侧都由发送方给出 `tvalid`、接收方给出 `tready`。因此在输入侧，上游给 FIFO 数据和 `s_axis_tvalid`，FIFO 向上游返回 `s_axis_tready`。在输出侧，FIFO 给下游数据和 `m_axis_tvalid`，下游向 FIFO 返回 `m_axis_tready`。`axis_fifo.v` 第 115 行将它声明为 `input wire m_axis_tready`。在 X10 中，`fpga_core.v` 第 279 行把 UDP 发送侧的 ready 传回，第 586 行接到 FIFO 的这个输入。[FIFO 两侧的端口方向](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/lib/axis/rtl/axis_fifo.v#L97-L119) · [发送侧 ready 的来源](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L276-L281)

**信号含义从哪里查？为什么 64 位一拍最多传 8 字节？** Arm 规范表 2-1 定义信号，第 2.2 节定义握手，第 2.5 节规定 `TKEEP[i]` 对应 `TDATA[8*i+7:8*i]`。每次握手交付一个数据字，64 位有 8 个字节位置。`tkeep=0xFF` 表示 8 个位置都有效，`0x1F` 表示低 5 个位置有效。即使某个数据字节恰好为零，只要对应的标记为 1，接收端仍要收下它。[Arm 信号表](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c#page=16) · [TKEEP 与数据字节的对应关系](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c#page=24)

**`KEEP_WIDTH = ((DATA_WIDTH+7)/8)` 是协议要求还是代码定义？设为 4 时，13 字节要握手几次？** 协议规定，使用 `TKEEP` 时，每个数据字节对应一位标记。模块作者据此写出默认参数，用整数运算将数据位数除以 8 并向上取整。X10 配置 `DATA_WIDTH=64`、`KEEP_WIDTH=8`，13 字节按顺序装满前一拍，分为 8 + 5 字节。换成 32 位数据和 4 位掩码，分为 4 + 4 + 4 + 1 字节，共四次握手。如果保留 64 位数据，只把掩码改成 4 位，8 个字节位置就无法各自取得一位标记。[FIFO 参数定义](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/lib/axis/rtl/axis_fifo.v#L39-L47)

## 2026-11-26 · 第二个 UDP 请求直接回显

在 `fpga_core` 端口 1 的 XGMII 仿真中，两包共用一次复位。FPGA 在第一轮从 ARP 应答学到主机 `.100` 的 MAC。第二轮只有主机的 UDP 请求和 FPGA 的 UDP 回包，省去了 FPGA 的 ARP 广播请求和主机的 ARP 应答。

## 2026-11-24 · ARP 什么时候需要发广播？

昨天已读完 UDP 回显通路，并在 Ubuntu 上通过了 `fpga_core` 的原始用例（`1 passed in 3.57s`，退出码 `0`）。今天沿着回包路径深入一层，单独验证 `arp` 模块。**目标是用两段日志解释，同一子网中的两个 IP 为什么一个能直接查到 MAC，另一个需要先发广播。** 64 位 ARP 用例已在 Ubuntu 通过。

### 1. 先读两种输入，写下预测

打开 `tb/arp/test_arp.py` 第 149～223 行。第 157 行的 `tb.send(test_pkt)` 模拟主机从以太网上发来一帧 ARP 请求，发送者是 `192.168.1.100`。第 178 和 189 行的 `arp_req_source.send(...)` 则模拟 FPGA 内部的 IPv4 发送逻辑，分别向 ARP 模块查询 `.100` 和 `.102` 的 MAC。开跑前先预测，哪一次**内部查询**会在以太网口产生新的 ARP 广播？[上游激励与断言](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/tb/arp/test_arp.py#L149-L223)

### 2. 在 Ubuntu 运行 64 位 ARP 用例

从 SELF 主仓库根目录打开 Bash，沿用昨天已经通过基线的虚拟环境。下面只选 64 位数据宽度，终端原始输出保存在独立的 `sim/x10-arp64.log`。

```bash
git pull --ff-only
cd ethernet-x10
source sim/.venv/bin/activate
set -o pipefail
SIM=icarus python -m pytest -v -s --log-cli-level=INFO \
  'verilog-ethernet/tb/arp/test_arp.py::test_arp[64]' \
  2>&1 | tee sim/x10-arp64.log
run_status=$?
printf '退出码 %s\n' "$run_status"
```

### 3. 对照日志，回到 RTL

在日志中搜索 `Cached read` 和 `Uncached read, inside subnet`。前者看紧随其后的 `Read value`，后者先看 `RX packet` 的目的 MAC、ARP 的 `op` 和 `pdst`，再看 `Read value`。把观察与下表对照。

| 内部查询 | 预期链路行为 | 预期查询结果 |
| --- | --- | --- |
| `192.168.1.100` | 模块已从先前收到的 ARP 请求学到该主机地址，直接返回缓存结果。 | `error=0`，MAC 为 `5a:51:52:53:54:55`。 |
| `192.168.1.102` | 模块发出目的 MAC 为 `ff:ff:ff:ff:ff:ff` 的 ARP 请求，`op=1`、`pdst=192.168.1.102`。测试台随后代主机应答。 | 收到应答后返回 `error=0`，MAC 为 `6a:61:62:63:64:65`。 |

用两处 RTL 解释差异。`arp.v` 把收到的发送者 IP/MAC 提交给缓存，`arp_cache.v` 检查表项有效位和 IP 是否都匹配。[缓存写入](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp.v#L295-L302) · [缓存命中条件](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp_cache.v#L164-L170)

**Ubuntu 实测。** 一个 64 位 pytest 参数项内，cocotb 运行了输入停顿和输出背压的四种开关组合。下表用 `sim/x10-arp64.log` 中的 `run_test_004` 对照两次查询。[测试组合](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/tb/arp/test_arp.py#L319-L340)

| 实测项 | 本次结果 |
| --- | --- |
| 主机 `.100` 先询问 `.101` | 第 336 行开始 `test ARP request`。第 339 行（44000.00 ns），测试台收到 `.101` 给 `.100` 的单播应答，`op=is-at`，目的 MAC 为 `5a:51:52:53:54:55`。 |
| 内部查询 `192.168.1.100` | 第 340 行 `Cached read` 后，第 341 行（44048.00 ns）直接返回 `error=0, mac=99305320043605`，即 `5a:51:52:53:54:55`。 |
| 内部查询 `192.168.1.102` | 第 342 行开始 `Uncached read, inside subnet`。第 344 行（44224.00 ns），`.101` 发出 `op=who-has` 请求，以太网目的 MAC 为 `ff:ff:ff:ff:ff:ff`，ARP 目标为 `pdst=192.168.1.102`。测试台代 `.102` 应答后，第 346 行（44392.00 ns）返回 `error=0, mac=116966495052901`，即 `6a:61:62:63:64:65`。 |
| cocotb 汇总、pytest 汇总、退出码 | `TESTS=4 PASS=4 FAIL=0 SKIP=0`（累计仿真 58488.00 ns），pytest 显示 `1 passed in 1.72s`，终端退出码为 `0`。 |

**同一主机在同一次仿真中再发一包 UDP，预计哪两帧可以省去？** 在昨天的 X10 回显用例中，FPGA 已从第一笔事务的 ARP 应答学到主机 `.100` 的 MAC。如果紧接着收到同一主机的第二个 UDP 请求，且缓存项仍然有效，FPGA 就能直接取得目的 MAC 并封装回包。预计省去 FPGA 广播的 ARP 请求和主机发给 FPGA 的 ARP 应答，线上只剩主机发出的 UDP 请求与 FPGA 发回的 UDP 回包。[ARP 查询命中与未命中的处理](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp.v#L366-L384)

### 追加 30 分钟 · 在端口 1 验证第二个 UDP 请求（11 月 26 日已通过）

**0–5 分钟｜预测。** 画两行帧序。第一行用昨天实测的四帧作对照，第二行从同一主机再次向 `192.168.1.128:1234` 发 UDP 开始。圈出你预计 FPGA 接下来发出的第一帧。两笔事务共用一次 `tb.init()`，这样第一轮学到的 IP/MAC 映射才能用于第二轮。

**5–15 分钟｜扩展激励。** 在 Ubuntu 的 SELF 根目录打开 Bash。以下命令复用已有虚拟环境，并在 `sim/udp-pair/` 放一份可编辑的上游工作副本，原始基线仍可单独运行。

```bash
cd ethernet-x10
source sim/.venv/bin/activate
if [ ! -d sim/udp-pair ]; then
  git -C verilog-ethernet worktree add --detach "$PWD/sim/udp-pair" 77320a9
fi
tb_file=sim/udp-pair/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py
```

打开 `$tb_file`，把导入 `RisingEdge` 的一行改为 `from cocotb.triggers import RisingEdge, with_timeout`。在 `run_test` 的**第一轮载荷断言之后**、最后两个时钟沿之前插入下面这段。保留首轮的全部断言，沿用相同地址和端口，把第二包载荷倒序，这样第一包的回显就无法冒充第二包。[原测试的插入位置](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L139-L154)

```python
    second_payload = payload[::-1]
    second_pkt = Ether(src=test_pkt.src, dst=test_pkt.dst) / ip / udp / second_payload
    tb.log.info("UDP2 request")
    await tb.sfp_source[0].send(XgmiiFrame.from_payload(second_pkt.build()))

    frame = await with_timeout(tb.sfp_sink[0].recv(), 20, "us")
    reply = Ether(bytes(frame.get_payload()))
    tb.log.info("UDP2 first reply: %s", reply.summary())
    assert IP in reply and UDP in reply, reply.summary()
    assert (reply.src, reply.dst) == (second_pkt.dst, second_pkt.src)
    assert (reply[IP].src, reply[IP].dst) == (ip.dst, ip.src)
    assert (reply[UDP].sport, reply[UDP].dport) == (udp.dport, udp.sport)
    assert bytes(reply[UDP].payload) == second_payload
    tb.log.info("UDP2 echo verified")
```

**15–25 分钟｜跑仿真。** 在刚才的终端运行工作副本中的测试。第二轮只取端口 1 的下一帧，不再由主机发送 ARP 应答。若第一帧是 ARP，日志会在断言前留下帧类型；若一直收不到帧，20 µs 的仿真时间上限会结束等待。[cocotb 1.7.2 的 with_timeout](https://docs.cocotb.org/en/v1.7.2/triggers.html#cocotb.triggers.with_timeout)

```bash
set -o pipefail
SIM=icarus python -m pytest -v -s --log-cli-level=INFO "${tb_file}::test_fpga_core" \
  2>&1 | tee sim/x10-udp-pair.log
run_status=$?
printf '退出码 %s\n' "$run_status"
grep -nE 'UDP2|TESTS=|1 passed' sim/x10-udp-pair.log
```

**25–30 分钟｜验收。** 下表行号取自 11 月 26 日终端显示的 `sim/x10-udp-pair.log` 摘录。以 `UDP2 first reply` 的类型、`UDP2 echo verified`、pytest 的 `1 passed` 和退出码 `0` 共同确认。若实测与预测不同，记录实际首帧或超时位置，再对照 `arp.v` 中返回缓存 MAC 的分支。[发送侧的缓存查询](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp.v#L366-L384)

| 第二轮请求与 FPGA 发出的第一帧 | 倒序载荷检查 | cocotb / pytest / 退出码 |
| --- | --- | --- |
| 第 74 行（4377.60 ns）打印 `UDP2 request`。第 77 行（5632.00 ns）`UDP2 first reply` 显示 UDP 回包，方向为 `192.168.1.128:1234 → 192.168.1.100:5678`。 | 第 78 行（5632.00 ns）打印 `UDP2 echo verified`，回包与第二包从 `ff` 到 `00` 的 256 字节载荷一致。 | 第 85 行 `TESTS=1 PASS=1 FAIL=0 SKIP=0`（仿真 5644.80 ns）。第 91 行 `1 passed in 4.29s`，退出码 `0`。 |

## 2026-11-23 · 在 Ubuntu 上验证第一次 UDP 回显

**Ubuntu 基线已通过。** 今天只运行上游原始用例 `test_fpga_core.py::test_fpga_core`。目标是从仿真日志认出端口 1 上的四帧，并用断言确认最后一帧回给了谁、带回了哪些数据。整次实验在 Icarus 中运行，无需连接板卡。

### 1. 同步工程，准备环境

在 Ubuntu 的 Bash 中进入已有的 SELF 主仓库根目录，运行 `git pull --ff-only` 取回本计划。用 `command -v uv`、`command -v iverilog`、`command -v vvp` 检查工具。缺 Icarus 时用 `sudo apt install iverilog` 安装，缺 uv 时按其官方说明安装。[uv 安装说明](https://docs.astral.sh/uv/getting-started/installation/)

从主仓库根目录执行环境指南的第一段命令。它会初始化子模块、进入 `ethernet-x10/`、激活 Python 3.10 虚拟环境并安装固定版本的依赖。确认依赖安装成功、`iverilog -V` 能输出版本，且最后一行显示 `RTL OK`，然后留在同一个终端继续。若缺少 `RTL OK`，先检查测试所用的 `fpga/lib/eth` 是否为 Linux 工作副本中的目录符号链接。[Ubuntu 环境准备](udp-verification.md#在-ubuntu-准备仿真环境)

### 2. 预测四帧，再运行一个用例

开跑前，写下 FPGA 收到第一个 UDP 请求后最先发出什么帧，以及这帧在查询哪个 IP。然后在 `ethernet-x10/` 中执行下面的命令。终端会实时显示 INFO 日志，`sim/x10-pytest.log` 保存本次完整输出。

```bash
git -C verilog-ethernet rev-parse --short HEAD
python --version
set -o pipefail
SIM=icarus python -m pytest -v -s --log-cli-level=INFO \
  verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py::test_fpga_core \
  2>&1 | tee sim/x10-pytest.log
run_status=$?
printf '退出码 %s\n' "$run_status"
```

### 3. 用日志与断言验收

```bash
grep -nE 'test UDP RX packet|receive ARP request|send ARP response|receive UDP packet|run_test.*(PASS|passed)|1 passed' sim/x10-pytest.log
```

| 依次寻找的日志标记 | 预期方向 | 要从报文或断言中核对的内容 |
| --- | --- | --- |
| `test UDP RX packet` | 主机 → FPGA | 请求从主机端口 `5678` 发往 FPGA 端口 `1234`。 |
| `receive ARP request` | FPGA → 主机 | FPGA 广播查询 `192.168.1.100` 的 MAC。 |
| `send ARP response` | 主机 → FPGA | 主机返回自己的 MAC `5a:51:52:53:54:55`。 |
| `receive UDP packet` | FPGA → 主机 | 回包从 `1234` 发往 `5678`，载荷仍是从 `00` 到 `ff` 的 256 字节。 |

四条 INFO 标记在相应收发操作**之前**打印。判断成功还要同时看到 cocotb 的 `run_test` 为 `PASS`、pytest 的 `1 passed` 和退出码 `0`。若停在某一阶段，记下最后一个标记和紧随其后的错误或断言行，方便下次从同一处继续。[ARP 断言](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L103-L123) · [UDP 回包断言](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L135-L151)

**Ubuntu 实测回填**

| 记录项 | 本次实际结果 |
| --- | --- |
| 子模块提交、Python 和 Icarus 版本 | `77320a9471d19c7dd383914bc049e02d9f4f1ffb`，Python `3.10.22`，Icarus Verilog `12.0 (stable)`。 |
| cocotb 汇总、pytest 汇总、退出码 | `run_test` 为 `PASS`（仿真时间 4390.40 ns，实际用时 2.68 s）。cocotb 汇总为 `TESTS=1 PASS=1 FAIL=0 SKIP=0`，pytest 显示 `1 passed in 3.57s`，终端确认退出码为 `0`。 |
| 测试台阶段标记（`sim/x10-pytest.log`） | 121.60 ns 依次打印第 96 行 `test UDP RX packet` 和第 97 行 `receive ARP request`。<br>3596.80 ns 依次打印第 105 行 `send ARP response` 和第 106 行 `receive UDP packet`。 |
| 实际帧序与预测是否一致，或首次失败位置 | 与预测一致。端口 1 依次出现 UDP 请求、ARP 请求、ARP 应答、UDP 回包。主机在 4377.60 ns 收到发往 `192.168.1.100:5678` 的回包，载荷仍是从 `00` 到 `ff` 的 256 字节。 |

## 2026-11-20 · ExaNIC X10 UDP 回显走读与首次试跑

今天从 `test_fpga_core.py` 的输入和断言出发，沿 RTL 追踪端口过滤、ARP 查询和载荷 FIFO。实验选用上游提交 `77320a9471d19c7dd383914bc049e02d9f4f1ffb`，被测模块是 `fpga_core`，输入和输出都在端口 1 的 XGMII 接口。

### 阅读时提出的问题

**前面的步骤都是代码阅读吗？为什么先看第 166 行？**

走读得到的是对仿真的预测。第 166 行的 `test_fpga_core(request)` 是 pytest 入口，在这里能确认被测顶层和参与编译的 RTL，第 211 行启动仿真器。文件前部依次导入组包与仿真工具、定义测试平台 `TB`，再用 `@cocotb.test()` 标记第 87 行的 `run_test(dut)`。真正要观察的发包、等待和断言都在这个协程中。[pytest 入口](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L157-L219) · [测试过程](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L86-L154)

**`__init__(self, dut)` 和 `async def init(self)` 各做什么？**

第 89 行 `tb = TB(dut)` 自动调用前者，保存 DUT、启动周期为 6.4 ns 的时钟，并把 XGMII 收发端连到端口。第 91 行 `await tb.init()` 显式调用后者，先让复位为 0，等 10 个上升沿后置 1，再等 10 个上升沿后释放。时钟继续运行，当前测试等复位流程结束才开始发包。[TB 的连接和复位](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L41-L91)

**Scapy 用 `eth / ip / udp / payload` 组包，有什么规范？**

`/` 是 Scapy 的协议层组合运算符，右边的内容成为左边一层的载荷。第 101 行的 `build()` 将报文序列化。在这个请求中，EtherType `0x0800` 表示 IPv4，IPv4 协议号 `17` 表示 UDP，8 字节 UDP 头后跟 256 字节数据。ARP 帧的外层 EtherType 是 `0x0806`，第 116 行的 `ARP.ptype == 0x0800` 指的是 ARP 正在解析 IPv4 地址。[Scapy 官方组包说明](https://scapy.readthedocs.io/en/stable/usage.html#stacking-layers) · [RFC 894](https://www.rfc-editor.org/rfc/rfc894.html) · [RFC 791 §3.1](https://www.rfc-editor.org/rfc/rfc791.html#section-3.1) · [RFC 768](https://www.rfc-editor.org/rfc/rfc768.html) · [RFC 826](https://www.rfc-editor.org/rfc/rfc826.html)

**四个动作分别是谁做的？**

测试程序扮演主机。`sfp_source[0]` 驱动 FPGA 端口 1 的接收接口，`sfp_sink[0]` 观察该端口的发送接口。以下顺序来自原测试的激励和断言。

| 测试行 | 方向 | 预期事件 |
| --- | --- | --- |
| 103 | 主机 → FPGA | 从 `192.168.1.100:5678` 发往 `192.168.1.128:1234`，UDP 载荷依次为 `00` 到 `ff`。 |
| 107 | FPGA → 主机 | 广播 ARP 请求，询问主机 IP `192.168.1.100` 对应的 MAC。 |
| 135 | 主机 → FPGA | 返回 ARP 应答，声明主机 MAC 为 `5a:51:52:53:54:55`。 |
| 139 | FPGA → 主机 | 将 UDP 载荷从端口 `1234` 回送到主机端口 `5678`。第 145～151 行核对 MAC、IP、端口和载荷。 |

**首帧已经有主机 MAC，为什么还会发 ARP？有了 IP 又为什么需要 MAC？**

首帧的 Ethernet 源 MAC 确实是主机地址。这份 RTL 将 IPv4 帧和 ARP 帧分流，ARP 缓存用收到的 ARP 报文里的发送者 IP/MAC 更新。发送侧把请求的源 IP 作为回包目的 IP，首次查询缓存未命中时发 ARP 请求。后续同一映射仍命中时就可以直接封装回包。[帧类型分流](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/ip_complete_64.v#L208-L209) · [缓存写入](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp.v#L295-L302)

IPv4 地址属于网络层（L3），标识最终目的地。以太网 MAC 地址属于数据链路层（L2），标识这一段链路的下一跳。本例两端同属一个 /24 子网，下一跳就是主机。发往其他子网时，本工程改查网关 `192.168.1.1` 的 MAC，IP 头仍保留最终目的 IP。[下一跳选择](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/rtl/arp.v#L386-L411)

**为什么在 `fpga_core.v` 里找不到单独的 `tvalid`、`tready`、`tlast`？**

信号名带有通路前缀。第 285 行用 `match_cond_reg` 控制送给 FIFO 的 `tvalid`，第 286 行把 FIFO 的 `tready` 传回匹配的 UDP 通路，第 287 行将上游 `tlast` 接到 FIFO 输入。上升沿上 `tvalid && tready` 表示接受一拍，若该拍 `tlast` 也为 1，就接受了包尾。例化的 `udp_payload_fifo` 使用普通 FIFO 模式，实际的写入条件在 `axis_fifo.v` 第 310 行，写 RAM 和指针加一在第 337～338 行。[通路连线](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L283-L288) · [FIFO 写入](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/lib/axis/rtl/axis_fifo.v#L308-L340)

### 原始 run_test 在 Windows 上的首次试跑

今天在 Windows 的 `ethernet-x10/` 目录试跑了原始入口。

```powershell
python -B -m pytest -v -s verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py::test_fpga_core
```

Python 3.11.7 返回 `No module named pytest`，退出码为 1。测试在加载 pytest 时停止，`fpga_core` 尚未编译，四帧事务也尚未执行。

| 检查项 | 这次看到的结果 |
| --- | --- |
| Python 测试环境 | PowerShell 使用 MSYS2 的 Python，当前解释器也找不到 `cocotb`、`cocotb_test` 和 `scapy`。 |
| 仿真器 | 已安装 Vivado/XSim。这个 pytest 调用的 `cocotb-test 0.2.4` 默认用 Icarus Verilog，当前终端找不到编译器 `iverilog` 和运行器 `vvp`。 |
| RTL 路径 | Git 将示例下的 `fpga/lib/eth` 记录为目录符号链接。这份 Windows 副本将它检出为内容是 `../../../../` 的普通文件。实际的 `rtl/udp_64.v` 存在，测试第 163 行使用的 `lib/eth/rtl/` 路径却无法访问它。 |
| WSL | `wsl.exe --list --verbose` 报告此机尚未安装 WSL。 |

原生 Windows 可以配置这套工具。今天建议用已有的 Ubuntu 机器，在 Linux 文件系统里用 Git 检出工程可以保留目录链接，也能沿用项目记录的 Python 3.10 与 Icarus 流程。上次 Ubuntu 上通过的是 XSim 最小用例，Icarus 和 Python 测试依赖还需要在那台机器上核实。[cocotb-test 0.2.4 平台与仿真器说明](https://pypi.org/project/cocotb-test/0.2.4/) · [Ubuntu 工具记录](../riscv-systems/ubuntu-setup.md)

当时安排的下一步是换到 Ubuntu 运行同一用例，对照预测的四帧检查断言。具体命令与验收表已归入 11 月 23 日的实验计划。

**通过后再验证 ARP 缓存。** 在单独的实验用例中保持同一次仿真和同一主机地址，收到第一次回包后立即再发一帧 UDP。预测第二次从 FPGA 收到的第一帧就是 UDP 回包，再对比两次事务中出现的 ARP 帧数。重新启动 pytest 会重新执行复位，无法沿用第一笔事务建立的缓存。
