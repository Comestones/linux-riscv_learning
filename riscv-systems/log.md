# RISC-V 学习日志

## 2026-12-14 从 hello 的虚拟地址查到 L1 页表

**阶段 3 进行中。** 今天在用户态读到了 `hello` 的 5 个字节，进入内核后查了 `echo` 的 L2 根页表。由 `L2[0]` 算出的 `0x87f37000` 是 **L1 页表的起始地址**。下次从这张表的第 0 项继续，`hello` 的物理地址还待核对。

### 从用户缓冲区到根页表

在 Ubuntu 上沿用[双终端步骤](xv6.md#用-gdb-跟踪一次系统调用)，终端 A 运行 `make CPUS=1 qemu-gdb`，B 用 GDB 跟踪 `echo hello` 的第一次 `write`。本次仓库版本为 `aecde8d`，工具为 RISC-V GCC 13.3.0、QEMU 8.2.2 和 GDB Multiarch 15.1。GDB 输出保存在本机临时文件 `/tmp/xv6-phase3-gdb.log`。

| 停止位置 | 终端 B 的操作 | 本次读数 |
| --- | --- | --- |
| 用户态 `write` | 命中入口后执行一次 `si`，用 `x/i $pc` 和 `info registers pc a0 a1 a2 a7` 检查现场。 | 下一条指令是 `0x330` 处的 `ecall`，`a0/a1/a2/a7` 依次为 `1 / 0x3fe0 / 5 / 16`。 |
| 执行 `ecall` 前 | 用 `x/s $a1` 和 `x/5bx $a1` 读内存，再执行 `set $va = (unsigned long)$a1`。 | 在 `0x3fe0` 读到 `"hello"` 和十六进制字节 `68 65 6c 6c 6f`，补上了上次未确认的缓冲区内容。 |
| 内核 [syscall.c 第 142 行](xv6-riscv/kernel/syscall.c#L142) | 先执行 `tbreak kernel/syscall.c:142`，再 `continue`。命中后检查 `p p->name`、`p/x p->trapframe->a1`。 | 进程名为 `echo`，保存的用户地址仍为 `0x3fe0`。 |
| 同一断点 | 执行 `set $root = p->pagetable`，再读 `p/x $root` 和 `p/x $root[0]`。 | 该进程的 L2 根页表基址为 `0x87f33000`，第 0 项的内容为 `0x21fcdc01`。 |

### 用虚拟地址选表项

一张页表占 4096 字节，一个 64 位 PTE 占 8 字节，所以每张表有 `4096 / 8 = 512` 项，正好用 9 位索引。右移 21 位会移走 12 位页内偏移和 9 位 L0 索引，再用掩码 `0x1ff` 保留最低 9 位，就得到了 L1 索引。[页表类型和索引宏](xv6-riscv/kernel/riscv.h#L384)

| 字段 | GDB 命令 | 结果 |
| --- | --- | --- |
| VPN[2] | `p/d ($va >> 30) & 0x1ff` | 0 |
| VPN[1] | `p/d ($va >> 21) & 0x1ff` | 0 |
| VPN[0] | `p/d ($va >> 12) & 0x1ff` | 3 |
| 页内偏移 | `p/x $va & 0xfff` | `0xfe0`，即 4064 字节 |

不同进程可以用各自的用户页表把同一个虚拟地址映射到不同物理页。对这次的 `echo`，从 `0x3fe0` 读到 `h`，移到 `0x3fe1` 就读到 `e`。两次查询沿用相同的三级索引，只有页内偏移增加了 1。

### 从 L2 表项取出 L1 基址

在 B 执行 `set $e2 = $root[($va >> 30) & 0x1ff]`，再用 `p/x $e2` 读到 `0x21fcdc01`，与直接读 `$root[0]` 一致。逐位检查得到 `V=1`、`R=W=X=0`。这是有效的非叶子项，指向下一级页表。这些位不能用来判断内核能否修改 PTE 本身。

```text
(gdb) p/x ($e2 >> 10) << 12
$21 = 0x87f37000
```

按 [PTE2PA](xv6-riscv/kernel/riscv.h#L404) 先去掉低 10 位，得到物理页号 `0x87f37`，再左移 12 位得到 4 KiB 对齐的 L1 页表基址。

### 下次从 L1 的第 0 项继续

如果 B 仍停在这次的 `syscall()`，保持暂停，等每次出现 `(gdb)` 再逐行输入。若已重启 QEMU 或 GDB，先按[阶段 3 的步骤](xv6.md#阶段-3-手查-sv39-页表)重新取得 `$va`、`$root` 和 `$e2`，物理地址以新一轮查表结果为准。

```gdb
set $l1 = (unsigned long *)(($e2 >> 10) << 12)
set $e1 = $l1[($va >> 21) & 0x1ff]
p/x $e1
p/x $e1 & 0xf
```

- [ ] 确认 L1 表项低四位为 `0x1`，再取 L0 基址，读 `L0[3]` 并标出叶子项权限。
- [ ] 将物理页基址加上页内偏移，核对 `x/5bx $pa` 能否读到 `68 65 6c 6c 6f`。
- [ ] 在 [copyin 第 398 行](xv6-riscv/kernel/vm.c#L398)核对 `p/d $pa == pa0 + (srcva - va0)`，预期为 `1`。

**本次排错。** 第一次连接后提前输入了 `continue`。B 显示 `Continuing.` 时，后续输入虽然显示在终端里，暂停后 `info breakpoints` 却显示没有断点。在 B 按 **Ctrl+C** 回到 `(gdb)`，逐行加载符号、设置和检查断点，最后再 `continue`，就能在 A 运行 `echo hello` 时截住 `write`。

## 2026-12-07 用 GDB 跟踪 xv6 的 write

今天在 xv6 的 shell 里运行 `echo hello`，用 GDB 跟完了它的第一次 `write`。调用前，寄存器 `a0 = 1` 表示写到标准输出。回到用户态时，`a0 = 5` 表示内核成功写出了 `hello` 的 5 个字节。行尾的换行由 `echo` 再调用一次 `write(1, "\n", 1)` 写出。[echo.c 中的两次调用](xv6-riscv/user/echo.c#L10)

### 两个终端怎样配合

两个 Ubuntu 终端都进入 `riscv-systems/xv6-riscv/`。在 A 把交叉编译器的 `bin` 加入 `PATH`，`riscv64-linux-gnu-gcc --version` 显示 13.3.0。本次使用 QEMU 8.2.2 和 GDB Multiarch 15.1，记录时主仓库提交为 `7c27dd03ee`。

| 终端 | 操作 | 看到的现象 |
| --- | --- | --- |
| A · Ubuntu | `make CPUS=1 qemu-gdb` | QEMU 模拟一台单核 RISC-V 计算机。启动参数 `-S` 让 CPU 先暂停，此时 A 显示 `Now run 'gdb' in another window.`。 |
| B · Ubuntu | `gdb-multiarch -q -nx -x .gdbinit kernel/kernel` | GDB 载入内核符号，按项目配置连接 `127.0.0.1:26000`，显示 `0x0000000000001000 in ?? ()`。 |
| B · GDB | 逐条输入 `add-symbol-file user/_echo 0`、`thbreak *write if $a0 == 1 && $a2 == 5`、`info breakpoints`、`continue`。 | 加入用户程序的符号，在 `write` 入口设置一次性硬件断点。条件选中写到标准输出的 5 字节调用。 |
| A · xv6 | 看到 `init: starting sh` 和 `$` 后输入 `echo hello`。 | xv6 的 shell 启动 `echo`。B 显示 `Temporary breakpoint 1, write () at user/usys.S:30`，虚拟 CPU 随之暂停。 |

### 从用户态走到内核

在断点 1 输入 `x/3i $pc`，GDB 从当前程序计数器开始显示三条指令。

```text
=> 0x32e <write>:    li a7,16
   0x330 <write+2>:  ecall
   0x334 <write+6>:  ret
```

执行一次 `si` 后再用 `info registers pc a0 a1 a2 a7` 读寄存器。此时 `pc = 0x330`，CPU 即将执行 `ecall`。三个参数分别是 `a0 = 1`（文件描述符）、`a1 = 0x3fe0`（用户缓冲区地址）、`a2 = 5`（长度）。刚执行的 `li` 把 xv6 的 `SYS_write` 编号 `16` 放进了 `a7`。[用户态汇编的生成位置](xv6-riscv/user/usys.pl#L19) · [系统调用号](xv6-riscv/kernel/syscall.h#L17)

| 接下来停在哪里 | B 中的关键命令 | 实测与解释 |
| --- | --- | --- |
| 断点 2 · 陷阱入口 `uservec` | 在 `ecall` 处用 `set $ecall_pc = (unsigned long)$pc` 记下地址。执行 `thbreak *$stvec if $scause == 8 && $sepc == $ecall_pc`、`continue`、`info registers scause sepc`。 | 停在 `0x3ffffff000` 的 `csrw sscratch,a0`。`scause = 8` 表示用户态执行了 `ecall`，`sepc = 0x330` 指回触发它的指令。入口汇编先暂存用户的 `a0`，随后把用户寄存器存入当前进程的 `trapframe`。 |
| 断点 3 · 内核分发 `syscall` | `tbreak kernel/syscall.c:142`、`continue`、`bt 2`、`p p->name`。用 `set $tf = p->trapframe` 记住保存区，再读 `p/a syscalls[$tf->a7]`。 | 进程名为 `echo`，调用者是 `usertrap`。保存的 `a0/a1/a2/a7` 仍是 `1 / 0x3fe0 / 5 / 16`。分发表第 16 项为 `0x80004da8 <sys_write>`。`p/d $tf->epc - $ecall_pc` 得到 `4`，返回地址正好越过 `ecall`，落在 `0x334`。 |
| 断点 4 · 写处理函数 `sys_write` | `tbreak sys_write`、`continue`、`bt 3`。 | 调用栈从当前帧向上是 `#0 sys_write`、`#1 syscall`、`#2 usertrap`。对照源码，`sys_write` 取出文件描述符、地址和长度，交给 `filewrite`。 |

在 `syscall.c` 里，第 142 行 `num = p->trapframe->a7` 读取调用号，第 146 行 `p->trapframe->a0 = syscalls[num]();` 调用处理函数并保存返回值。[陷阱入口](xv6-riscv/kernel/trampoline.S#L21) · [返回地址加 4](xv6-riscv/kernel/trap.c#L60) · [内核分发](xv6-riscv/kernel/syscall.c#L142) · [sys_write](xv6-riscv/kernel/sysfile.c#L83)

### 返回值为什么连续看到三个 5

| B 中的命令 | 当时的输出 | 这个 5 在哪里 |
| --- | --- | --- |
| 在 `sys_write` 中执行 `finish`，再看 `x/i $pc`。 | `Value returned is $8 = 5`，下一条指令为 `0x800028be <syscall+58>: sd a0,112(s2)`。 | 处理函数已返回 5。此时 `s2` 指向 `trapframe`，下一条指令会把寄存器里的结果写到偏移 112 的 `a0` 字段。 |
| 再执行一次 `finish`，然后 `p/d $tf->a0`。 | 回到 `usertrap()`，读到 `$9 = 5`。 | 上一步的存储指令已经执行，5 在内核内存里的用户寄存器保存区。 |
| `tbreak *($tf->epc)`、`continue`，命中断点 5 后读 `x/i $pc` 和 `p/d $a0`。 | `0x334 <write+6>: ret`，`$10 = 5`。 | 内核已经恢复用户寄存器并执行 `sret`。此时直接读用户态 CPU 的 `a0` 就是 5，眼前的 `ret` 接下来会返回到 `echo.c`。 |

`$8`、`$9`、`$10` 是 GDB 的结果编号。原始输出由 B 中的 `set logging file /tmp/xv6-write-gdb.log` 和 `set logging enabled on` 记录。[trapframe 的字段偏移](xv6-riscv/kernel/proc.h#L55) · [恢复 a0 并执行 sret](xv6-riscv/kernel/trampoline.S#L147)

### 今天遇到的问题

- 第一次把多条命令一起粘贴到 B，GDB 报 `"on" or "off" expected.`，`info breakpoints` 显示断点列表为空。因此 A 的第一次 `echo hello` 直接输出并回到了 `$`。在 B 按 **Ctrl+C**，逐条输入并回车，确认断点后 `continue`，再在 A 运行一次就命中。后来设置源码行断点时的 `malformed linespec error` 也用同样的方法解决。
- 直接输入 `$tf->epc` 得到 `Undefined command`。在 GDB 里用 `p/x $tf->epc` 打印地址，用 `p/d $tf->epc - $ecall_pc` 打印地址差。
- 用户态读到了指针 `a1 = 0x3fe0`。随后还有一条 `Value can't be converted to integer.`，日志没有回显触发它的输入，缓冲区的字符串内容留到下次直接核对。

**下次从页表接着做。** 在 `echo` 的 `ecall` 前用 `x/s $a1` 核对缓冲区内容，再沿该进程的 Sv39 页表查本次读到的用户地址，记录各级页表项、最终的物理页和页内偏移。[页表与异常实验](xv6.md#页表与异常) · [walk 实现](xv6-riscv/kernel/vm.c#L99)
