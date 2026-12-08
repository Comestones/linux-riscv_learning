# xv6 的系统调用、页表与异常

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

1. Ubuntu 终端一在 xv6 目录运行 `make qemu-gdb`。终端二进入同一目录运行 `gdb-multiarch -nx -x .gdbinit`，使用 Makefile 生成的端口和内核符号。
2. 在 `syscall` 设断点并继续运行。从断下的进程辨认系统调用号、trapframe 中的参数、分发表以及返回值写回的位置。选择一次 `write`，对照用户态的 `ecall`、内核入口、分发和返回用户态的顺序。[内核分发](xv6-riscv/kernel/syscall.c)
3. 做 MIT 的 `trace` 实验时，按同一学年的说明另取实验仓库和指定分支。保存测试命令、结果和一次断点记录。[MIT 2025 系统调用实验](https://pdos.csail.mit.edu/6.1810/2025/labs/syscall.html) · [实验调试指南](https://pdos.csail.mit.edu/6.1810/2025/labs/guidance.html)

## 页表与异常

在 `kernel/vm.c` 中选一个用户虚拟地址，按 Sv39 逐级查 PTE，记录权限和页内偏移。再沿 `kernel/trap.c` 与 trampoline 汇编对照一次陷入，解释 `scause`、`sepc` 和 `stval` 对这次现象分别说明什么。能画出一次转换并从寄存器说明异常原因后，再按兴趣深入调度、锁或文件系统。主投 MCU 或 FPGA 时，一次完整的 GDB 跟踪即可作为这个分支的阶段成果。[MIT xv6 教材](https://github.com/mit-pdos/xv6-riscv-book)

## 转向嵌入式 Linux/BSP

选 Buildroot 的 `qemu_riscv64_virt_defconfig`，按该版本说明构建并启动 Linux。用生成的交叉工具链编译一段 C 自测程序，随根文件系统部署，在目标 shell 里用脚本运行并检查退出码。留存 defconfig、镜像版本、启动日志和测试结果。取得真实目标板后，按板卡设备树、驱动与外设的实际行为补一次板测。[Buildroot 配置](https://github.com/buildroot/buildroot/blob/master/configs/qemu_riscv64_virt_defconfig) · [配套 QEMU 启动说明](https://github.com/buildroot/buildroot/blob/master/board/qemu/riscv64-virt/readme.txt)
