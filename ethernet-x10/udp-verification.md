# 跟踪一个 UDP 回包并运行 X10 自检

业务 RTL 和测试都在主仓库的 `verilog-ethernet/example/ExaNIC_X10/fpga/` 下。pytest 入口 `test_fpga_core` 编译同一示例的 `rtl/fpga_core.v`。cocotb 的 `run_test` 在一次复位后先检查两轮 UDP 回显，再向两个不同的目的端口发包，每轮都核对 MAC 收发帧计数。[业务核心源码](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v) · [完整自检](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py)

## 用一笔事务读 RTL

| 测试中的事件 | 在 RTL 或波形里找什么 |
| --- | --- |
| 主机从 `192.168.1.100:5678` 向 `192.168.1.128:1234` 发 UDP | 从端口 1 的 XGMII 输入追到 UDP 头。看 `rx_udp_dest_port` 如何产生 `match_cond`，再找报头和 payload 各自的握手。 |
| FPGA 发 ARP 请求，主机给出 ARP 应答 | 区分回包目的 IP 和对应 MAC 的来源。记录载荷暂存的位置，以及哪个条件让等待结束。 |
| FPGA 输出 UDP 回包 | 核对两端 MAC/IP、UDP 端口和 payload。沿 `valid/ready` 找到一次被接受的数据传输，标出帧尾。 |

原测试从 `fpga_core` 的 XGMII 收发，板级 GTH、SFP 和外部链路留给实板验证。背压适合放在可控制 `ready` 的内部流接口或 FIFO 模块测试。读源码时按“一笔事务、一个时钟域、一个检查点”逐层记录实际实例和信号。

## 在 Ubuntu 准备仿真环境

用 Linux 的 Git 工作副本保留目录符号链接，按固定提交的 `tox.ini` 配置独立的 Python 3.10 环境。以下命令在 Ubuntu 的 Bash 中执行，从主仓库根目录开始。需要 `uv` 和 Icarus Verilog，`iverilog -V` 应能返回版本。每次运行的计划与结果集中在[学习日志](log.md)。[上游依赖清单](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/tox.ini) · [uv 的 Python 工具说明](https://docs.astral.sh/uv/guides/install-python/)

```bash
cd ethernet-x10
mkdir -p sim
if [ ! -x sim/.venv/bin/python ]; then
  uv python install 3.10
  uv venv --python 3.10 sim/.venv
fi
source sim/.venv/bin/activate
uv pip install pytest==7.2.1 pytest-xdist==3.1.0 pytest-split==0.8.0 \
  cocotb==1.7.2 cocotb-bus==0.2.1 cocotb-test==0.2.4 \
  cocotbext-axi==0.1.20 cocotbext-eth==0.1.22 scapy==2.5.0 jinja2==3.1.2
iverilog -V
test -f verilog-ethernet/example/ExaNIC_X10/fpga/lib/eth/rtl/udp_64.v && echo "RTL OK"
```

## 基线之后的两个小实验

### 复现 MAC 帧计数

一次仿真跑完四轮，先读日志里的 `UDP1` 和 `UDP2`。端口 1 的 MAC 用户侧在 `clk` 上升沿接受帧尾（`tvalid && tready && tlast`）时加一。首轮 RX 加 2（UDP 请求、ARP 应答），TX 加 2（ARP 请求、UDP 回包）。第二轮 ARP 缓存命中，RX 和 TX 各加 1。这六个帧尾让第五步从累计值 `(3, 3)` 开始。[仿真命令](#3-运行仿真并核对日志) · [两轮计数与波形](log.md#端口-1-的六个帧尾)

ADV 的串口查询可复用串口终端工程。[串口终端](../uart-fifo-terminal/README.md)

### 阶段 4 第 5 步 UDP 目的端口过滤

#### 1. 在 RTL 中预测哪一包会回显

打开主仓库的 `fpga_core.v`，搜索下面两行。IDE 中 `sim/udp-pair/` 下的同名文件是 12 月 2 日的工作副本。假设 `rx_udp_hdr_valid=1`，把目的端口依次代入 `1235`、`1234`，先写下两次的 `match_cond` 和 `tx_udp_hdr_valid`。[端口比较与回包头](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L256)

```verilog
wire match_cond = rx_udp_dest_port == 1234;
assign tx_udp_hdr_valid = rx_udp_hdr_valid & match_cond;
```

接着搜 `rx_fifo_udp_payload_axis_tvalid` 和 `rx_udp_payload_axis_tready`。处理 `1235` 的载荷时，`no_match_reg` 让接收侧可以一直取到末拍，`match_cond_reg=0` 使回显 FIFO 的写入有效信号保持为 0。回到 `rx_frame_count`，看它在 MAC 用户侧计数的位置，预测这包会让哪个计数器加一。[载荷握手](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L299) · [MAC 帧计数器](verilog-ethernet/example/ExaNIC_X10/fpga/rtl/fpga_core.v#L86)

#### 2. 在测试台跟踪两笔请求

打开 `run_test()`，从 `assert delta2 == (1, 1)` 往下读。两包都从主机 `192.168.1.100:5678` 发到 FPGA `192.168.1.128`，沿用第二轮的 ARP 缓存。`read_counts(dut)` 在 `clk` 下降沿读取上升沿已更新的计数器。把这次读数减去上一包结束时的读数，就得到本包的增量。

- **UDP3 发往 1235。** 保留第二包倒序的 256 字节载荷，只改 UDP 目的端口。`send()` 将帧放入源队列，`await tb.sfp_source[0].wait()` 等主机发完并回到空闲，然后 `Timer(20, units="us")` 计满 20 µs 仿真时间。期间不从接收队列取帧，期满检查 `tb.sfp_sink[0].empty()`，任何完整输出帧都会使断言失败。同时要求相对 `(rx2, tx2)` 的增量为 `(1, 0)`，这样也验证了请求确实到达 MAC。[UDP3 激励与断言](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L184)
- **UDP4 发往 1234。** 换成 64 个 `0xA5`，用 `with_timeout(..., 20, "us")` 等端口 1 发出的第一帧。核对回包的 MAC、IP 源和目的地址互换，UDP 端口为 `1234 → 5678`，载荷逐字节相同。相对 `(rx3, tx3)` 的增量应为 `(1, 1)`。这包能检出过滤上一包后接收通路卡住或 FIFO 混入旧载荷的问题。[UDP4 激励与断言](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L197) · [回包字段检查](verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py#L91)

#### 3. 运行仿真并核对日志

准备好上面的 Python 环境后，从主仓库根目录新开一个 Bash 终端执行。每次运行会在本机生成日志和 FST 波形。

```bash
cd ethernet-x10
tb=verilog-ethernet/example/ExaNIC_X10/fpga/tb/fpga_core
set -o pipefail
WAVES=1 SIM=icarus sim/.venv/bin/python -m pytest -v -s --log-cli-level=INFO \
    "$tb/test_fpga_core.py::test_fpga_core" 2>&1 | tee sim/x10-stage4-step5.log
printf '退出码 %s\n' "$?"
grep -E 'frame delta|quiet window|UDP4 echo verified|TESTS=|[0-9]+ passed' sim/x10-stage4-step5.log
```

按日志顺序对照下表。`frame delta` 是本轮增量，右列是波形中两个寄存器的读数。四轮在同一个 pytest 用例内完成，验收时还应看到 `UDP4 echo verified (64 bytes of 0xA5)`、`TESTS=1 PASS=1 FAIL=0 SKIP=0`、`1 passed` 和退出码 `0`。

| 请求 | 本轮 RX / TX 增量 | 包后 RX / TX 累计 |
| --- | --- | --- |
| UDP1，首次回显，含 ARP 解析 | 2 / 2 | 2 / 2 |
| UDP2，缓存命中 | 1 / 1 | 3 / 3 |
| UDP3，端口 1235 | 1 / 0 | 4 / 3 |
| UDP4，端口 1234 | 1 / 1 | 5 / 4 |

#### 4. 在 GTKWave 对照丢弃和回显

在刚才的终端运行 `gtkwave "$tb/sim_build/test_fpga_core/fpga_core.fst"`，展开顶层 `fpga_core`。先加 `clk`、`rx_udp_hdr_valid`、`rx_udp_hdr_ready`、`rx_udp_dest_port`、`match_cond`、`tx_udp_hdr_valid`、`rx_frame_count` 和 `tx_frame_count`。把端口设为十进制。读握手时看 `clk` 上升沿左侧的信号值，报头 valid 和 ready 同为 1 就在该沿交付。读更新后的计数时看上升沿右侧。

- 放大 **5.9–6.3 µs**。在 `6009.6 ns` 接受 `1235` 的报头，`match_cond=0`、`tx_udp_hdr_valid=0`。在 `6201.6 ns`，RX 从 3 变为 4。加上 `rx_udp_payload_axis_` 开头的 `tvalid`、`tready`、`tlast` 和 FIFO 的 `rx_fifo_udp_payload_axis_tvalid`，找出接收侧交付末拍、FIFO 写入有效仍为 0 的上升沿。
- 放大 **26.1–26.5 µs**。在 `26118.4 ns` 接受 `1234` 的报头，`match_cond=1`、`tx_udp_hdr_valid=1`。加上 `rx_fifo_udp_payload_axis_tready`，数出 FIFO 的 8 次写握手（每拍 8 字节）。最后在 `26400.0 ns` 看到 TX 从 3 变为 4。[12 月 3 日波形与日志读数](log.md#udp-目的端口过滤实测)

要直接读出每包写了几拍，展开 `udp_payload_fifo` 并加入 `wr_ptr_reg`。这两包对应的十六进制指针变化分别为 `040 → 040`、`040 → 048`。将显示格式设为十进制，就能读出起点 64 和终点 72。[写指针、时间区间与端口的问答](log.md#端口和波形问答)

如果 UDP3 的收、发增量都是 0，先查 `rx_axis_tvalid && rx_axis_tready && rx_axis_tlast` 有没有交付请求帧尾。如果 UDP4 超时，先看 UDP3 的载荷末拍是否已握手，再看 UDP4 的 `tx_udp_hdr_valid` 和 FIFO 写握手。

复跑时记下 Git 提交、平台和工具版本，再记输入、DUT 边界、断言、退出码及日志位置。

## 在 Ubuntu 运行原始 pytest

需要复核 11 月的单包基线时，可在 `ethernet-x10/` 下另取上游原版。初次运行下面的 `clone` 和 `switch` 取得当时的源码，随后复用本机虚拟环境。12 月 2 日的补丁保留了从这份基线到阶段 4.1 的差异。[上游原始用例](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/tb/fpga_core/test_fpga_core.py) · [历史补丁](patches/phase-4.1-mac-frame-count.patch)

```bash
git clone --no-checkout https://github.com/alexforencich/verilog-ethernet.git sim/upstream-77320a9
git -C sim/upstream-77320a9 switch --detach 77320a9471d19c7dd383914bc049e02d9f4f1ffb
tb=sim/upstream-77320a9/example/ExaNIC_X10/fpga/tb/fpga_core
set -o pipefail
SIM=icarus sim/.venv/bin/python -m pytest -v -s --log-cli-level=INFO \
    "$tb/test_fpga_core.py::test_fpga_core" 2>&1 | tee sim/x10-pytest.log
```
