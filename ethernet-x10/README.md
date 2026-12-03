# ExaNIC X10 的 10G 以太网 UDP 回显

这是串口与 FIFO 之后的第二个项目。用一笔发往 UDP 端口 1234 的事务读懂已有 FPGA 工程，再把观察到的握手、ARP 解析和实际回包对应起来。适合 FPGA 网络接口、技术应用和模块集成验证。

## 工程框架

主机向 `192.168.1.128:1234` 发一个 UDP 包，FPGA 从同一个 10G 端口把载荷原样送回。收帧、解析协议和构造回包都由 FPGA 内并行工作的 Verilog 模块完成。**实板顶层是 `fpga`**，它把 SFP 端口、收发器和 `fpga_core` 接起来。**原始仿真的顶层是 `fpga_core`**，Python 测试扮演主机，直接驱动和观察 MAC 与 PHY 之间的 XGMII 接口。该接口收、发各有 64 位数据和 8 位控制信号。

```mermaid
flowchart TB
    PHY["实板端口 1<br/>SFP+、GTH 与 10GBASE-R PHY"]
    TB["仿真主机 · cocotb<br/>XgmiiSource / XgmiiSink"]

    subgraph CORE["fpga_core · 回显设计"]
        MAC["eth_mac_10g_fifo<br/>10G MAC 与收发帧 FIFO"]
        ETH["eth_axis_rx / eth_axis_tx<br/>拆出或拼回以太网帧头"]
        subgraph STACK["udp_complete_64 · 硬件协议栈"]
            subgraph NET["ip_complete_64"]
                IP["ip_64<br/>IPv4 收发"]
                ARP["arp / arp_cache<br/>ARP 收发与地址缓存"]
            end
            UDP["udp_64<br/>UDP 解包与封包"]
        end
        APP["回显逻辑<br/>匹配端口 1234，构造回包头"]
        FIFO["udp_payload_fifo<br/>暂存 UDP 载荷"]
    end

    PHY <-->|XGMII| MAC
    TB <-->|XGMII| MAC
    MAC <-->|AXI4-Stream 帧数据| ETH
    ETH <-->|IPv4 帧| IP
    ETH <-->|ARP 帧| ARP
    IP -. 查询下一跳 MAC .-> ARP
    IP <-->|IPv4 协议号 17| UDP
    UDP <-->|UDP 报头| APP
    UDP <-->|UDP 载荷| FIFO
    APP -. 端口匹配时允许写入 .-> FIFO
```

双向实线表示收、发两条数据通路，虚线表示查询或控制。**读图时先跟一帧 UDP 向下走**，到达回显逻辑后分开看报头和载荷。**再跟回包向上走**，如果发送侧尚未缓存主机的 MAC，就沿 ARP 分支先发广播请求。收到主机的 ARP 应答后，FPGA 才能把 UDP 回包封成发往主机的以太网帧。

| 源码入口 | 打开后先看什么 |
| --- | --- |
| [板级顶层 fpga.v](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga.v) | 找 `sfp_phy_inst` 和 `core_inst`，用 `sfp_1_rxd_int` 追 PHY 到核心的接收方向，用 `sfp_1_txd_int` 追发送方向。板级接了两个 SFP 端口，回显只使用端口 1，端口 2 的发送端持续输出空闲控制字符。 |
| [eth_mac_10g_fifo.v](verilog-ethernet/rtl/eth_mac_10g_fifo.v) · [eth_axis_rx.v](verilog-ethernet/rtl/eth_axis_rx.v) · [eth_axis_tx.v](verilog-ethernet/rtl/eth_axis_tx.v) | MAC 在 XGMII 与 AXI4-Stream 之间收发整帧，收发 FIFO 连接端口时钟与业务时钟。随后 `eth_axis_rx` 拆出目的 MAC、源 MAC 和 EtherType，发送时 `eth_axis_tx` 将这些字段拼回帧头。 |
| [udp_complete_64.v](verilog-ethernet/rtl/udp_complete_64.v) · [ip_complete_64.v](verilog-ethernet/rtl/ip_complete_64.v) · [arp.v](verilog-ethernet/rtl/arp.v) | 先看 EtherType 如何把 IPv4（`0x0800`）和 ARP（`0x0806`）分开，再看 IPv4 的协议号 `17` 如何选中 UDP。发送方向上，IPv4 向 ARP 模块查询下一跳 MAC，ARP 帧和 IPv4 帧共用同一个 MAC 发出。 |
| [业务核心 fpga_core.v](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v) · [axis_fifo.v](verilog-ethernet/lib/axis/rtl/axis_fifo.v) | 搜 `match_cond` 找到端口过滤。匹配时，请求的源 IP 成为回包目的 IP，两个 UDP 端口互换。再搜 `udp_payload_fifo`，看载荷怎样经同一业务时钟下的 FIFO 送回发送侧。 |
| [测试平台 test_fpga_core.py](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py) | pytest 收集 `test_fpga_core`，由它调用 cocotb-test 启动仿真器（默认 Icarus Verilog）。`run_test` 经 `sfp_source[0]` 注入 UDP 请求和 ARP 应答，从 `sfp_sink[0]` 核对两轮回包，读取 `rx_frame_count` 和 `tx_frame_count` 断言每轮增量。 |

## 学习路线

截至 2026-12-02，**阶段 4.1 的 MAC 帧计数自检已通过**。在两轮 UDP 回显中，端口 1 的收、发计数首轮各加 2，ARP 缓存命中后各加 1。已在 GTKWave 中对照六个帧尾的握手沿和累计值。[端口 1 的六个帧尾](log.md#端口-1-的六个帧尾)

| 阶段 | 要学会什么 | 怎样验收 | 进度 |
| --- | --- | --- | --- |
| 1 · 工程框架 | 从实板顶层 `fpga` 找到 PHY、MAC、协议栈和回显逻辑，指出仿真主机从哪里接入。 | 沿端口 1 画出一帧的往返路径，并在图上标出 `fpga_core` 的 XGMII 边界。[工程框架与源码入口](#工程框架) | 已走读，Vivado 已展开 RTL |
| 2 · 逐帧解释 UDP 回显 | 从主机和 FPGA 两侧解释每帧由谁发送、为什么需要它，以及 FPGA 如何得到回包目的 MAC。 | 对照同一次仿真的两轮流量，解释首轮的 UDP 请求 → ARP 请求 → ARP 应答 → UDP 回包，以及缓存命中后为何只剩 UDP 请求和回包。用第二包独有的 256 字节载荷核对回显。[实测记录](log.md) | 原始回显、ARP 缓存及连续两包实验均已通过 |
| 3 · 逐拍读 AXI4-Stream 与 FIFO | 跟踪 `udp_payload_fifo` 输出，区分末拍出现、下游施加背压和末拍被接收这三个时刻。 | 在波形上圈出末拍停顿的周期，标出 `tvalid && tready && tlast` 同时为 1 的上升沿，解释这一拍为何只传一次。[13 字节载荷的末拍](log.md#13-字节载荷的末拍) | 波形验收通过，末拍等待三个上升沿，在 780 ns 交付一次 |
| **4 · 修改 RTL 并写自检用例** | 给端口 1 的 MAC 用户侧增加收、发帧计数器，各自在接受帧尾时加一。 | 在 cocotb 中断言复位值和每轮计数增量，再把增量对应到 GTKWave 中的 UDP、ARP 帧尾。[复现实验](udp-verification.md#复现-mac-帧计数) | 4.1 两轮自检与波形核对通过，目的端口过滤为可选后续实验 |
| 5 · 时钟、时序与上板 | 从端口 1 TX 时钟追到业务时钟，核对 MAC 收发 FIFO 两侧的时钟，并与单时钟的 `udp_payload_fifo` 对照。 | 综合、布局布线后，核查时钟约束、跨时钟域（CDC）报告及建立和保持余量。有 X10 板卡时，用主机抓包和 ILA 对照同一笔回显。[Vivado 信号与报告](vivado.md#下一步看哪些信号与报告) | 工程已重建，时序和板级收发待实测 |

**下一次可做目的端口过滤。** 沿用已命中 ARP 缓存的主机，先向 `1235` 发包，在观察窗口内检查 RX 加 1、TX 加 0，再向 `1234` 发包，检查回显载荷和两个方向各加 1。[扩展实验](udp-verification.md#基线之后的两个小实验)

`verilog-ethernet/` 是主仓库直接跟踪的源码目录。它从 Alex Forencich 的上游提交 `77320a9471d19c7dd383914bc049e02d9f4f1ffb` 导入，包含本项目的端口 1 帧计数器和两包自检。上游后续开发已转至 Taxi。[导入的上游版本](https://github.com/alexforencich/verilog-ethernet/tree/77320a9471d19c7dd383914bc049e02d9f4f1ffb) · [工程许可证](verilog-ethernet/COPYING) · [AXI-Stream 库许可证](verilog-ethernet/lib/axis/COPYING)

Linux 仿真与 Vivado 工程从这个目录读取 RTL。工作目录中的 Tcl 脚本用于创建工程和导出报告。[create_project.tcl](create_project.tcl) · [inspect_design.tcl](inspect_design.tcl)
