# 嵌入式、FPGA 与 RISC-V 项目学习路线

每周合计投入约 5～7 小时。先用 Cardputer-Adv 做一台能查 FPGA 状态的串口终端，练好驱动、RTL 和自检，再读 ExaNIC X10 的 10G 以太网工程。RISC-V 系统与 Linux RDMA 按目标岗位选学。

同一个串口外设可以用于三种岗位准备。嵌入式方向交付 C 驱动和故障日志，FPGA 方向交付 RTL、时序报告与板上波形，数字 IC 验证方向交付能抓住边界错误的回归和覆盖记录。

| 顺序 | 做什么 | 具体从哪里开始 |
| --- | --- | --- |
| 1 · 串口与 FIFO | 让终端持续收数时仍能查询 FPGA 的版本、状态和计数，定位一次掉数发生在哪一层。 | 先看[共用接口和项目规划](uart-fifo-terminal/README.md)。写固件看 [FreeRTOS 六周实验](uart-fifo-terminal/learn-freertos.md)，实现外设看 [FPGA 设计与上板](uart-fifo-terminal/fpga-uart-fifo.md)，测边界和覆盖率看 [FIFO 验证](uart-fifo-terminal/fifo-verification.md)。 |
| 2 · 10G 以太网 | 在 X10 上跟踪一次 UDP 请求，解释为什么发回数据前会先发 ARP 请求。 | 按 [X10 项目规划](ethernet-x10/README.md)重建 [Vivado 工程](ethernet-x10/vivado.md)，再用 [UDP 回包与 cocotb 实验](ethernet-x10/udp-verification.md)验证数据通路。 |
| 选修 · RISC-V 系统 | 做内核或 BSP 时跟踪一次系统调用。做处理器验证时对照指令跟踪和定时器访问。 | 从 [RISC-V 项目规划](riscv-systems/README.md)选 [xv6 与 GDB](riscv-systems/xv6.md) 或 [Ibex 裸机与验证](riscv-systems/ibex.md)。 |
| 选修 · Linux RDMA | 读用户态 verbs 和连接管理代码，再用可用的 RDMA 设备验证一次通信。 | 按 [RDMA 源码、构建与通信实验](linux-rdma/README.md)推进。 |

**当前进度（2026-12-15）。** 在 Ubuntu 上用 GDB 跟完 xv6 的一次 `write`，又手查了 `echo` 的 Sv39 三级页表。手算地址与 `copyin` 的源地址一致，读出的 5 个字节是 `hello`。阶段 3 实验已完成，下一步观察写缺页。[RISC-V 学习日志](riscv-systems/log.md#2026-12-15-用-copyin-验证-sv39-地址转换) · [阶段 4 实验](riscv-systems/xv6.md#阶段-4-观察一次写缺页)

Windows 已用 Vivado MCP 展开 X10 RTL。XSim 最小用例和 X10 原始 UDP 回显用例也已通过。X10 阶段 4.2 已用 MAC 帧计数和 FIFO 写握手验证 UDP 端口过滤，阶段 5.1 已核对端口 1 的时钟域，5.2 布线后时序通过，5.3 待上板。串口终端、独立计数器与 FIFO 实验待做。[X10 学习日志](ethernet-x10/log.md#布线后最差的两条路径在哪里) · [第五阶段实验计划](ethernet-x10/vivado.md#第五阶段实验计划)

## 获取工程

```bash
git clone https://github.com/Comestones/linux-riscv_learning.git
cd linux-riscv_learning
```

X10 的完整源码、实验 RTL 和 cocotb 用例都随主仓库检出。直接在 `ethernet-x10/verilog-ethernet/` 编辑并提交，另一台电脑用 `git pull --ff-only` 同步。[X10 源码](ethernet-x10/verilog-ethernet/) · [UDP 回显与端口过滤自检](ethernet-x10/udp-verification.md#复现-mac-帧计数) · [上游许可证](ethernet-x10/verilog-ethernet/COPYING)

xv6 的内核、用户程序和构建脚本也随主仓库检出。直接在 `riscv-systems/xv6-riscv/` 编辑，提交并推送后，其他电脑就能用 `git pull --ff-only` 同步。[xv6 源码](riscv-systems/xv6-riscv/) · [QEMU 启动步骤](riscv-systems/xv6.md#重现已完成的启动) · [上游许可证](riscv-systems/xv6-riscv/LICENSE)

**已克隆旧版的电脑只需迁移一次。** 在旧版主仓库根目录，查看下表中哪些目录含有 `.git`。对每个含有 `.git` 的目录，先用 `git -C <目录> status --short` 检查改动。工作区干净且要保留的本地波形、镜像或其他构建结果已另存时，再执行对应命令。

| 旧子模块目录 | 首次更新前执行 |
| --- | --- |
| `ethernet-x10/verilog-ethernet/` | `git submodule deinit -- ethernet-x10/verilog-ethernet` |
| `riscv-systems/xv6-riscv/` | `git submodule deinit -- riscv-systems/xv6-riscv` |

然后运行 `git pull --ff-only`。如果两个旧子模块都未初始化，直接拉取即可。若旧目录里还有要保留的改动或实验结果，也可以在旁边新建一个克隆，保留原工作区。

学习 RDMA 时，在主仓库根目录运行 `git submodule update --init --recursive -- linux-rdma/rdma-core` 取得 rdma-core 的固定版本。[rdma-core 许可证](https://github.com/linux-rdma/rdma-core/blob/04da5a0496764ce7f4c11d8f5b28d2d613f8902b/COPYING.md)

Windows 与 Ubuntu 各用自己的工作副本，通过 Git 同步。同一次实验记录提交、工具版本、运行命令和结果。Vivado 构建目录、报告、波形和 Python 环境在本机生成。学习机已有的工具版本与跨机复现方式见 [Ubuntu 环境记录](riscv-systems/ubuntu-setup.md)。
