# xv6 的系统调用、页表、设备中断与调度

主仓库直接跟踪 `riscv-systems/xv6-riscv/` 下的源码，导入自 MIT 的 xv6-riscv 提交 `fa2ddcb7ca87a77af579380a6eafd5aff163b44f`，保留了原始 MIT 许可证。今后的内核与用户程序改动都可以在这个目录里直接提交。[本仓库的 xv6 源码](xv6-riscv/) · [上游提交](https://github.com/mit-pdos/xv6-riscv/commit/fa2ddcb7ca87a77af579380a6eafd5aff163b44f) · [许可证](xv6-riscv/LICENSE)

该版本要求 QEMU ≥ 7.2。2026-11-18 用 Ubuntu 的 RISC-V GCC 13.3.0、Binutils、QEMU 8.2.2 和 GDB Multiarch 15.1 完成首次启动。[Makefile](xv6-riscv/Makefile)

## 重现已完成的启动

在已装好 RISC-V GCC、Binutils 和 QEMU 的 Ubuntu 上，从主仓库根目录执行以下命令。

```bash
cd riscv-systems/xv6-riscv
make qemu
```

看到 `init: starting sh` 和 `$` 后，依次输入 `ls`、`echo hello`、`cat README`。首次运行分别列出了镜像文件、输出了 `hello`、读出了 README。当时的临时日志位置为 `/tmp/xv6-first-boot-20261118.log`。退出时先按 **Ctrl+A**，松开后单按 **x**。回到 Ubuntu，打开 `user/echo.c` 对照输出。

## 用 GDB 跟踪一次系统调用

2026-12-07 在单核 QEMU 上跟完了 `echo hello` 的第一次 `write`。五个断点的命令、寄存器读数和排错经过见 [12 月 7 日学习日志](log.md#2026-12-07-用-gdb-跟踪-xv6-的-write)。

两个 Ubuntu 终端都进入 `riscv-systems/xv6-riscv/`。先在 A 确认交叉编译器可用。上次这台机器的编译器在临时目录，若 `riscv64-linux-gnu-gcc --version` 找不到命令且该目录仍在，可在 A 执行 `export PATH="/tmp/riscv-sources-izkm5onb/bin:$PATH"` 后重试。

终端 A 运行 `make CPUS=1 qemu-gdb`，看到 `Now run 'gdb' in another window.` 后，在终端 B 运行 `gdb-multiarch -q -nx -x .gdbinit kernel/kernel`。项目的 `.gdbinit` 会连接本次 QEMU 的调试端口。[启动规则](xv6-riscv/Makefile#L186)

**终端 B 在 `(gdb)` 下逐行输入，每行按一次回车。** 在新会话中按下面的条件截住写向标准输出的 5 个字节。B 显示 `Continuing.` 后，等 A 出现 xv6 的 `$`，在 A 输入 `echo hello`。

```gdb
add-symbol-file user/_echo 0
thbreak *write if $a0 == 1 && $a2 == 5
info breakpoints
continue
```

命中 `write` 后，复习系统调用可按[上次的五个断点](log.md#从用户态走到内核)跟到返回。继续学页表就从这里进入阶段 3。下文的源码行号对应本仓库版本。单独做阶段 4～6 时，连接后直接 `continue`，等 A 出现 `$`，再在 B 按 **Ctrl+C** 回到 `(gdb)` 设置断点。

**MIT 选修。** 做 `trace` 时另取对应学年的实验仓库和 `syscall` 分支，保存测试命令、结果和一次断点记录。[MIT 2024 系统调用跟踪实验](https://pdos.csail.mit.edu/6.1810/2024/labs/syscall.html) · [实验调试指南](https://pdos.csail.mit.edu/6.1810/2024/labs/guidance.html)

## 页表与异常

### 阶段 3 手查 Sv39 页表

**第一次，找到 `hello`（约 30 分钟）。** 按[双终端步骤](#用-gdb-跟踪一次系统调用)停在用户态 `write` 的第一条指令。执行 `si` 后用 `x/i $pc` 确认下一条是 `ecall`。在用户页表仍生效时读取字符串和原始字节，把这次的虚拟地址保存为 `$va`。

```gdb
si
x/i $pc
x/s $a1
x/5bx $a1
set $va = (unsigned long)$a1
```

应读到 `"hello"` 和 `68 65 6c 6c 6f`（十六进制）。以 12 月 7 日的 `0x3fe0` 为例，4 KiB 页面内的偏移是 `0xfe0`，从高到低的三级索引是 `0、0、3`。复现时以本次 `$va` 为准。[页面大小与索引宏](xv6-riscv/kernel/riscv.h#L389)

**第二次，读懂页表项（30～45 分钟）。** 用户程序访问内存时，CPU 的内存管理单元（MMU）负责地址转换。xv6 的 `copyin` 从用户空间复制数据时，会用软件查询这份用户页表。每张表有 512 项，每项 8 字节。虚拟地址的第 38～30、29～21、20～12 位依次选出 L2、L1、L0 的页表项（PTE），低 12 位是页内偏移。[三级查询](xv6-riscv/kernel/vm.c#L99)

在内核分发处确认进程名为 `echo`、保存的 `a1` 与 `$va` 一致，再从进程结构取用户页表根。若中途重启了 QEMU，先重做前面的断点和取址步骤。[进程的用户页表](xv6-riscv/kernel/proc.h#L98)

```gdb
tbreak kernel/syscall.c:142
continue
p p->name
p/x p->trapframe->a1
set $root = p->pagetable
```

**第三次，手算物理地址并核对（45～60 分钟）。** 从 L2 开始逐级记录索引和 PTE。对这个 4 KiB 映射，前两级应满足 `V=1` 且 `R/W/X` 全为 0，确认后再取下一级表地址。若读到无效项或提前遇到叶子项，停下核对进程、地址和页大小。[PTE 标志与 PTE2PA](xv6-riscv/kernel/riscv.h#L395)

```gdb
set $e2 = $root[($va >> 30) & 511]
p/x $e2
p/x $e2 & 0xf
set $l1 = (unsigned long *)(($e2 >> 10) << 12)
set $e1 = $l1[($va >> 21) & 511]
p/x $e1
p/x $e1 & 0xf
set $l0 = (unsigned long *)(($e1 >> 10) << 12)
p/x $l0
p/x &$l0[($va >> 12) & 511]
set $e0 = $l0[($va >> 12) & 511]
p/x $e0
p/x $e0 & 0x1f
set $pa = (($e0 >> 10) << 12) + ($va & 0xfff)
p/x $pa
x/5bx $pa
```

`$e0 & 0x1f` 的低五位从低到高分别是有效、可读、可写、可执行和用户可访问。这里可以用 `x/5bx $pa` 复核数据，因为 xv6 的内核页表把这段物理内存直接映射到了同值的内核虚拟地址。[内核直接映射](xv6-riscv/kernel/vm.c#L41)

最后执行 `tbreak kernel/vm.c:398 if srcva == $va && pagetable == $root`，再执行 `continue`。条件同时匹配用户地址和根页表，避免停在其他进程的复制操作上。在 `copyin` 即将复制数据时读 `p/x srcva` 和 `p/x pa0 + (srcva - va0)`。`walkaddr` 给出物理页基址 `pa0`，`copyin` 再加上页内偏移。[walkaddr](xv6-riscv/kernel/vm.c#L122) · [copyin](xv6-riscv/kernel/vm.c#L383)

**验收**　画出 `$va → L2 → L1 → L0 → 物理页基址 + 偏移`，标出叶子项权限。执行 `p/d $pa == pa0 + (srcva - va0)` 应得到 `1`，两次读取的五个字节应逐字节一致。

**两次运行为什么地址不同？** 两次单核 QEMU 都在虚拟地址 `0x3fe0` 读到 `hello`，叶子项低五位均为 `0x17`。内核动态分配物理页，一次得到 `0x87f1c000 + 0xfe0 = 0x87f1cfe0`，12 月 15 日实测为 `0x87f47000 + 0xfe0 = 0x87f47fe0`。复现时用同一轮的 `copyin` 结果核对手算地址。[实测路径和排错记录](log.md#本次查表路径) · [两道巩固题](log.md#需要巩固的两道题)

### 阶段 4 观察一次写缺页

1. 在 B 执行 `tbreak vmfault`、`continue`，等 A 回到 `$` 后运行 `usertests lazy_alloc`。这个用例先申请一段延迟分配的内存，再逐段写入。[用例](xv6-riscv/user/usertests.c#L2691) · [分配路径](xv6-riscv/kernel/vm.c#L459)
2. 在 B 用 `bt 2` 确认调用者为 `usertrap`，用 `info registers scause sepc stval` 记录原因、出错指令地址和访问的虚拟地址。此次写缺页预期 `scause = 15`。用 `set $fault_pc = (unsigned long)$sepc` 保存指令地址。
3. 执行 `finish`，确认 `vmfault` 返回非零，再看 `p/x p->trapframe->epc`。执行 `thbreak *$fault_pc`、`continue`、`x/i $pc`，观察返回用户态后即将重试的存储指令。再执行 `continue`，在 A 核对 `test lazy_alloc: OK`。[缺页处理与系统调用分支](xv6-riscv/kernel/trap.c#L52)

**验收**　说明 `sepc` 和 `stval` 分别指向哪条指令和哪个数据地址。对照上次的 `ecall`，解释为什么系统调用完成后跳过 `ecall`，而缺页处理成功后回到原指令重试。

## 阶段 5 跟踪 UART 和外部中断

1. 等 A 回到 `$`，在 B 按 **Ctrl+C**，执行 `tbreak uartwrite if n == 5`、`continue`，在 A 运行 `echo hello`。命中后用 `bt 5` 找到 `sys_write → filewrite → consolewrite → uartwrite`，用 `x/5bx buf` 核对 `hello` 的五个字节。[控制台写入](xv6-riscv/kernel/console.c#L63)
2. 执行 `tbreak kernel/uart.c:94`、`continue`，用 `p/x buf[i]` 读即将发送的字节。对照 `WriteReg(THR, buf[i])` 和 `UART0 + THR` 算出发送寄存器地址。这里的内存映射 I/O（MMIO）让 CPU 通过一次存储指令把一个字节交给串口。[UART 寄存器](xv6-riscv/kernel/uart.c#L16) · [发送循环](xv6-riscv/kernel/uart.c#L81) · [平台地址与中断号](xv6-riscv/kernel/memlayout.h#L21)
3. 执行 `tbreak uartintr`、`continue`，用 `bt 2` 确认从 `devintr` 进入。再执行 `tbreak plic_complete`、`continue`、`p irq`。对照平台级中断控制器（PLIC）的 `plic_claim` 和 `plic_complete`，说明内核如何取得中断号并通知处理完成。[外部中断分发](xv6-riscv/kernel/trap.c#L192) · [PLIC](xv6-riscv/kernel/plic.c#L35)

**验收**　把 `hello` 首字节 `0x68`、发送寄存器地址 `0x10000000` 和 UART 中断号 `10` 对应到源码。说明发送忙时谁等待，UART 可再次发送时谁清除 `tx_busy` 并唤醒等待者。[UART 中断处理](xv6-riscv/kernel/uart.c#L143)

## 阶段 6 跟踪 shell 睡眠与唤醒

1. 在 B 执行 `tbreak kernel/console.c:104`、`continue`。若 A 已在等输入，按一次回车，让 shell 再次尝试读取空控制台。命中后执行 `tbreak kernel/proc.c:569`、`continue`。用 `set $sh = p` 保存进程指针，检查 `p $sh->name`、`p $sh->pid` 和 `p $sh->state`。[等待控制台输入](xv6-riscv/kernel/console.c#L104) · [睡眠](xv6-riscv/kernel/proc.c#L562)
2. 确认进程为 `sh` 且状态是 `SLEEPING` 后，执行 `tbreak kernel/proc.c:590 if p == $sh`、`continue`。在 A 按回车提交一行。B 命中后执行 `next`，再用 `p $sh->state` 查看 `RUNNABLE`。[回车触发唤醒](xv6-riscv/kernel/console.c#L179) · [wakeup](xv6-riscv/kernel/proc.c#L576)
3. 执行 `tbreak kernel/proc.c:453 if p == $sh`、`continue`，再次核对 PID 和状态。此时调度器已将 shell 设为 `RUNNING`，即将切回它的内核上下文。[调度器](xv6-riscv/kernel/proc.c#L429) · [swtch 汇编](xv6-riscv/kernel/swtch.S#L9)
4. 执行 `tbreak swtch`、`continue`、`x/2i $pc`，观察保存 `ra` 和 `sp` 的两条指令。用 `p/d $a1 == (unsigned long)&$sh->context` 验证待恢复的上下文属于这个 shell，预期为 `1`。

**验收**　画出同一个 PID 的 `SLEEPING → RUNNABLE → RUNNING`，标出触发每次变化的函数。对照 `swtch.S` 和 `trampoline.S`，说明 `context` 如何保存内核切换所需的 `ra`、`sp` 等寄存器，`trapframe` 如何保存返回用户态所需的现场。[两种保存结构](xv6-riscv/kernel/proc.h#L1)

结束调试时，在 B 的 `(gdb)` 下依次执行 `detach` 和 `quit`，再在 A 按 **Ctrl+A**，松开后按 **x**。把断点、命令、观察值和解释记入[学习日志](log.md)。之后可按兴趣继续看锁或文件系统，也可选 [Ibex 处理器验证](ibex.md) 或下方的 Linux/BSP 分支。[MIT xv6 教材](https://github.com/mit-pdos/xv6-riscv-book)

## 转向嵌入式 Linux/BSP

选 Buildroot 的 `qemu_riscv64_virt_defconfig`，按该版本说明构建并启动 Linux。用生成的交叉工具链编译一段 C 自测程序，随根文件系统部署，在目标 shell 里用脚本运行并检查退出码。留存 defconfig、镜像版本、启动日志和测试结果。取得真实目标板后，按板卡设备树、驱动与外设的实际行为补一次板测。[Buildroot 配置](https://github.com/buildroot/buildroot/blob/master/configs/qemu_riscv64_virt_defconfig) · [配套 QEMU 启动说明](https://github.com/buildroot/buildroot/blob/master/board/qemu/riscv64-virt/readme.txt)
