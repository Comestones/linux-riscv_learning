# FreeRTOS 学习方案：用 Cardputer-Adv 做 FPGA 串口终端

2026-11-20 制定，2026-12-15 更新。**第一周第 1、2 天已完成，下次从第 3 天的周期对照实验继续。** [实验记录与复习](#第一周实验记录与复习) · [第一周逐日安排](#第一周逐日安排) · [共用接口规格](README.md#串口和寄存器约定)

本轮以 FreeRTOS 为主线，沿用每周合计 5～7 小时的预算。第一周只需 Windows、Cardputer-Adv 和 USB-C 数据线。第二周开始用模拟对端，第六周用相同输入复测，有合适的 FPGA 实板时再换对端。

**结项目标**是在 ADV 持续收日志时仍能按键查询。要能说清两个应用任务各自在等什么、谁唤醒它们，并用同一批 6000 行输入说明一次改动对漏行和按键延迟的影响。出现积压时，用接收序号、队列投递失败数和画面提交时间定位原因。

## 1. 每台设备负责什么

| 设备 | 负责的工作 | 交付给下一步的结果 |
| --- | --- | --- |
| Windows 开发机 | VS Code 编写 C/C++，ESP-IDF 构建并通过 USB-C 烧录 ADV、采集板端日志。有 USB-UART 转接器时，用第二个串口运行模拟 FPGA 的脚本。进入 FPGA 实验时再用 Vivado 2025.1 / XSim 验证 UART RTL | 固件版本、启动日志和模拟器收发记录。FPGA 实验另存断言与波形 |
| M5Stack Cardputer-Adv | ESP32-S3 运行 FreeRTOS。键盘输入命令，LCD 显示结果，扩展 UART 与对端通信。板上统计序号缺口、溢出次数和按键响应时间 | 可脱离电脑操作的终端，以及能与发送记录核对的接收统计 |
| 3.3 V USB-UART 转接器（手头有时使用） | USB 接 Windows，逻辑串口接 ADV，传输测试流量。ADV 自身的 USB-C 单独用于烧录和日志 | 若暂无转接器，第 2 周先做引脚回环，再用板内测试任务模拟对端，向解析入口投递日志和查询回复。单、双任务版都用同一输入，取得转接器后补测物理串口 |
| Ubuntu 学习机 | 在同一 Git 提交上跑 FIFO 回归。进入第二个项目时再按 [X10 基线步骤](../ethernet-x10/udp-verification.md)跑 pytest/cocotb。选修 micro-ROS 时运行 Agent | 回归日志、失败种子，选修时另记 ROS 2 话题结果 |
| FPGA 目标板（有实板时） | FPGA 逻辑实现 UART 命令应答。普通开发板返回版本、FIFO 状态与样本计数，后续的 X10 实验可另接 SFP 状态和 MAC 帧计数。通过板卡原理图确认引脚和电平后接线 | 首次联调保存真实 bitstream 的版本回复、状态变化和样本计数。只有工程源码时，先交付 RTL 仿真结果 |

**接线。** ADV 的 EXT 14 针口 Pin 12 / GPIO13（TX）接对端 RX，Pin 14 / GPIO15（RX）接对端 TX，Pin 4 接公共地。两端分别供电，设置 115200、8N1、无流控。后续接 X10 时先查实板连接器和 I/O 电压。示例的四条 GPIO 约束均已注释，标注为 `LVCMOS18`。若实板为 1.8 V，两个收发方向分别使用支持推挽信号的 1.8 V ↔ 3.3 V 电平转换。[ADV 官方引脚表](https://docs.m5stack.com/zh_CN/core/Cardputer-Adv) · [X10 工程约束](https://github.com/alexforencich/verilog-ethernet/blob/77320a9471d19c7dd383914bc049e02d9f4f1ffb/example/ExaNIC_X10/fpga/fpga.xdc)

## 2. 六周实验与验收

每周用约 1 小时读本周用到的接口，3～4 小时写程序和上板，1～2 小时复测并记录。每周保留能重跑的固件版本和一份原始日志。

| 学习周 | 在终端上练什么 | 本周怎样验收 |
| --- | --- | --- |
| 1 · 任务、阻塞与周期 | 在 `app_main()` 用 `xTaskCreate()` 建立心跳任务，用另一任务扫键、显示。比较相对延时和按固定周期唤醒 | 两种写法各记录连续 60 次心跳，算出最短、最长间隔和累计偏差。用一次按键说明心跳阻塞期间哪个任务可以运行 |
| 2 · 单任务与有限等待 | 在一个应用循环中读 UART、扫键、刷新 LCD。关闭本地回显，短接 TX/RX 发 `abc123`。写一个最小的 Windows 模拟器，让它发递增的 `SEQ` 日志并回复 `id` | 短接时收到一次，断开后收到零次。按 `I` 能显示模拟器返回的版本。按第 4 节跑 6000 行，保存单任务版和按键延迟基线 |
| 3 · 队列与任务协作 | 将第 2 周的循环拆成 UART 和界面两个任务。用 `xQueueCreate()` 建命令、结果队列，用 `xQueueSend()`、`xQueueReceive()` 按值传递。保持输入和绘屏周期与基线一致 | 串行查询 `id` 100 次，核对 100 条有效回复。重跑 6000 行，对照两版的序号缺口、队列积压和按键延迟，解释一条命令如何从键盘到达 UART |
| 4 · 优先级、队列容量与过载 | 固定发送速率，逐步增大绘屏耗时，找到能复现积压的负载。固定该负载，只改结果队列深度或 UART 任务优先级中的一项 | 保存稳定、过载和调参复测三组数据。记录驱动事件、队列投递失败数和任务最小剩余栈空间，指出最先积压的位置及改动的实际效果 |
| 5 · 查询超时与恢复 | 补齐模拟器的 `stat`、`cnt` 回复。一次只发一条查询，从发出时开始计 500 ms。UART 任务分次有限等待，收到 `SEQ` 仍沿用该查询的截止时间 | 分段回复只显示一次，未知命令显示 `ERR cmd`。对端静默或只发日志时，查询均能超时显示“未更新”，期间键盘仍可编辑。恢复对端后手动重查成功 |
| 6 · 结课复测与联调 | 重新上电，用模拟对端依次复测稳定负载、过载和超时恢复。用日志跟踪一次按键的入队、串口收发和画面提交。有电平匹配的 FPGA 实板时，用相同的 `id`、`stat`、`cnt` 查询真实外设 | 留下单、双任务对照结果，说明任务何时阻塞、队列为何积压，以及哪项改动影响了按键延迟。有实板时另存真实 build ID、溢出状态和累计接收数 |

### 第一周实验记录与复习

#### 第 1 天 · 2026-12-10 · 已完成首次上板

在 Windows 的 **ESP-IDF 5.4 CMD** 中确认版本为 v5.4.2，编译 `hello_world`，通过 USB-C 烧录到 Cardputer-Adv（ESP32-S3）。当时端口为 `COM5`，控制台使用 USB Serial/JTAG。普通 PowerShell 曾提示找不到 `idf.py`，从开始菜单打开上述终端即可加载工具链。重新插板后先核对 COM 号。

启动日志节选：

```text
I (90) main_task: Started on CPU0
I (100) main_task: Calling app_main()
Hello world!
This is esp32s3 chip with 2 CPU core(s), WiFi/BLE, silicon revision v0.2, 2MB external flash
```

倒计时结束后出现 `Restarting now.` 和 `RTC_SW_CPU_RST`，对应示例主动调用 `esp_restart()`。启动时还检测到 8 MB Flash，镜像头配置为 2 MB，因此示例按 2 MB 报告容量。复查时可对照 [sdkconfig](hello_world/sdkconfig) 中的 `CONFIG_ESPTOOLPY_FLASHSIZE`。

#### 第 2 天 · 2026-12-15 · 已完成独立心跳任务

在 `app_main()` 中用 `xTaskCreate()` 创建 `heartbeat_task`，栈大小 4096 字节，优先级 5。每轮先读 `esp_timer_get_time() / 1000`，打印序号与毫秒时间戳，再调用 `vTaskDelay(pdMS_TO_TICKS(1000))` 进入阻塞。构建时在 `main/CMakeLists.txt` 中声明 `PRIV_REQUIRES esp_timer`。

串口记录中，第一条心跳早于创建成功提示。主任务返回后，心跳序号仍然递增。

```text
I (101) main_task: Calling app_main()
Heartbeat 0, time = 13 ms
Heartbeat task created
I (101) main_task: Returned from app_main()
Heartbeat 1, time = 1008 ms
Heartbeat 2, time = 2008 ms
Heartbeat 3, time = 3008 ms
Heartbeat 4, time = 4008 ms
Heartbeat 5, time = 5008 ms
Heartbeat 6, time = 6008 ms
Heartbeat 7, time = 7008 ms
Heartbeat 8, time = 8008 ms
Heartbeat 9, time = 9008 ms
Heartbeat 10, time = 10008 ms
Heartbeat 11, time = 11008 ms
Heartbeat 12, time = 12008 ms
```

| 心跳数 | 相邻间隔数 | 最短 | 最长 | 平均 | 累计偏差 |
| --- | --- | --- | --- | --- | --- |
| 13 | 12 | 995 ms | 1000 ms | 999.58 ms | −5 ms |

首个间隔为 `1008 − 13 = 995 ms`，其余 11 个均为 1000 ms。累计偏差为 `(12008 − 13) − 12 × 1000 = −5 ms`。工程的 `CONFIG_FREERTOS_HZ=100`，每个 Tick 为 10 ms。延时从调用时所在的 Tick 计数，首个间隔会受调用时刻、打印耗时和调度影响。这 13 条记录用于验证任务连续运行，第 6 天仍需分别采集两组 60 次心跳。

#### 容易混淆的地方

| 当时的理解或疑问 | 复习时怎样判断 |
| --- | --- |
| 以为主任务结束后心跳能继续，完全是因为 `while (1)`。 | 循环决定函数里的代码重复执行。`xTaskCreate()` 让心跳拥有独立的任务控制块和栈。ESP-IDF 在 `app_main()` 返回后用 `vTaskDelete(NULL)` 删除调用它的主任务，调度器仍能选中心跳任务。若直接调用 `heartbeat_task(NULL)`，主任务会一直停在循环里。 |
| 以为删掉 `vTaskDelay()`，心跳只执行一次。 | `while (1)` 仍会继续循环。删掉延时会取消每轮的定时阻塞，输出速度还受 `printf()` 影响。若要执行一次后结束，任务可清理资源后调用 `vTaskDelete(NULL)`。 |
| 为什么先出现 `Heartbeat 0`，再出现 `Heartbeat task created`？ | 创建成功后，新任务就有机会执行。创建者要等 `xTaskCreate()` 返回后才打印成功提示。日志能确认打印顺序，判断心跳跑在哪个核心还需记录核号。 |
| 延时到期能否保证立即打印？ | 到期只让任务从阻塞态转为就绪态。调度器选中它后才进入运行态，执行到取时语句时才得到日志里的时间戳。 |

**已答对的调度题。** 在同一核心上，若高优先级任务持续计算、始终就绪，低优先级任务可能饥饿。两个同优先级任务都持续就绪且启用时间片轮转时，100 Hz 下通常约每 10 ms 轮换一次。这里的同核条件很重要，ADV 的 ESP32-S3 有两个核心。

**已讨论，待上板验证。** 若要从其他任务控制心跳，用 `xTaskCreate()` 的第六个参数接收任务句柄。`vTaskSuspend(handle)` 挂起后可用 `vTaskResume(handle)` 恢复，观察序号是否延续。删除后句柄失效。涉及锁或外设时，先通知任务清理资源并自行退出。电脑上按 `Ctrl + ]` 只会退出串口监视器。

**源码复习顺序。** 在本机 ESP-IDF v5.4.2 的 `components/freertos/` 下，先看 `app_startup.c` 第 83、100、208～210 行，追踪主任务创建、启动调度器和主任务退出。再看 `FreeRTOS-Kernel/tasks.c` 第 1575、3295 行，跟踪任务加入延时列表和回到就绪列表的过程。

#### 第 3 天从这里继续

1. **先恢复第 2 天的基线。** 12 月 15 日复盘时，本地 `hello_world/main/hello_world_main.c` 已注释掉延时调用。复现上面的日志时，在 `count++` 后启用 `vTaskDelay(pdMS_TO_TICKS(1000))`，确认序号约每秒递增一次，保存这一版。
2. **先预测，再测量。** 两版都在取时间戳之后、周期等待之前加入相同的 100 ms 模拟处理。先写下两种写法下相邻两次取时的预计间隔，说明这 100 ms 在每一版里如何计入周期。
3. **只换等待方式。** A 版保留相对延时。B 版在循环外用 `xTaskGetTickCount()` 初始化 `last_wake`，循环内调用 `xTaskDelayUntil(&last_wake, pdMS_TO_TICKS(1000))`。保存两版日志，用相邻时间戳之差核对预测。

### 第一周逐日安排

七次合计 **6 小时**，可从任意一天开始。先做出每秒一次的心跳，再让同一块板在等待下次心跳时处理按键。

| 学习日 | 动手内容 | 当天留下什么 |
| --- | --- | --- |
| 第 1 天 · 60 分钟 | 打开 Windows 的 ESP-IDF v5.4.2 终端。复制 IDF 的 `examples/get-started/hello_world`，在副本中依次运行 `idf.py set-target esp32s3`、`idf.py build`、`idf.py -p COMx flash monitor`。将 `COMx` 换成 ADV 的实际端口。[Windows 工具链安装](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/get-started/windows-setup.html) | 记录 `idf.py --version` 输出和板上启动日志 |
| 第 2 天 · 45 分钟 | 把 `app_main()` 中的倒计时和 `esp_restart()` 换成 `xTaskCreate()`。心跳任务每轮输出序号和 `esp_timer_get_time()`，再用 `vTaskDelay(pdMS_TO_TICKS(1000))` 等待。ESP-IDF 已启动调度器。[示例入口源码](https://github.com/espressif/esp-idf/blob/v5.4.2/examples/get-started/hello_world/main/hello_world_main.c) | 保存一段连续序号，标出任务在哪次调用中进入阻塞 |
| 第 3 天 · 45 分钟 | 复制第 2 天的版本，在循环前用 `xTaskGetTickCount()` 初始化唤醒时刻，改用 `xTaskDelayUntil()` 设定 1 秒周期。给两版每轮加入相同的 100 ms 模拟处理时间 | 保存两个可切换的版本，写下对相邻心跳间隔的预测 |
| 第 4 天 · 60 分钟 | 在 ADV 出厂示例的学习副本中沿用板级组件和配置。读 `display_init()`、`keyboard_init()`，把演示菜单换成一个小界面，在 LCD 上显示刚按下的键 | 按一次 `I`，核对读到的字符和屏幕显示 |
| 第 5 天 · 45 分钟 | 让一个界面任务独占键盘和 LCD，每 20 ms 扫键一次，与心跳任务一起运行。给两版心跳配上相同的界面任务 | 在相邻两次心跳之间按键，留下心跳、按键及画面提交的板上时间戳 |
| 第 6 天 · 60 分钟 | 在相同的按键和模拟处理负载下，两种等待方式各采集 60 个心跳时间戳。用 59 个相邻间隔求最小值和最大值，用首末时间差减去 59 秒求累计偏差 | 留下两行实测数据，解释处理时间怎样影响下一次唤醒 |
| 第 7 天 · 45 分钟 | 对照第 3 天的预测和第 6 天的数据，画出一次心跳从运行、阻塞到再次就绪的时间线。挑一次间隔最大的记录复测 | 保存固件版本、原始日志和一条结论，作为第 2 周串口实验的起点 |

学习固件用 ESP-IDF 的 C 接口练任务和队列。第 4 天使用 `M5Cardputer-UserDemo` 的 `CardputerADV` 分支，先在该分支运行 `python fetch_repos.py` 抓取依赖，再用 `idf.py build` 编译。Arduino 库里的 `inputText.ino` 可用来核对按键、退格、回车的显示效果。[ADV 出厂示例与构建说明](https://github.com/m5stack/M5Cardputer-UserDemo/tree/CardputerADV) · [显示和键盘初始化](https://github.com/m5stack/M5Cardputer-UserDemo/blob/CardputerADV/main/hal/hal.cpp) · [键盘输入示例](https://github.com/m5stack/M5Cardputer/blob/master/examples/Basic/keyboard/inputText/inputText.ino)

`vTaskDelay()` 从调用时起计算延时，`xTaskDelayUntil()` 从上一次计划唤醒的时刻推算下一周期。到期的任务进入就绪态，板上时间戳记录的是任务实际执行到取时语句的时刻。[ESP-IDF v5.4.2 FreeRTOS API](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/freertos_idf.html) · [板上微秒计时](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/esp_timer.html)

## 3. 两个应用任务怎样分工

第 2 周可以从 ADV 出厂示例的 `uart_helper.c` 取 UART2 配置。原例用 `portMAX_DELAY` 等待，回调每次收到一块字节。单任务基线先改为有限等待，用 `uart_write_bytes()` 发查询，把收到的字节跨次拼成行，同时接受 LF 和 CRLF。第 3 周沿用同一套行解析和统计代码，只改变任务分工。[官方 UART 接收任务](https://github.com/m5stack/M5Cardputer-UserDemo/blob/CardputerADV/main/hal/cap_lora868/uart/uart_helper.c#L46-L94)

- **界面任务独占键盘和 LCD。** 按 `I`、`S`、`C` 分别投递 `id`、`stat`、`cnt`。按键采样可从 20 ms 起步，屏幕每 100 ms 合并刷新一次。命令入队失败时显示“忙”，并继续响应输入。
- **串口任务独占 UART。** 从命令队列取请求，写串口，读取驱动缓冲并按行解析。按项目规格识别 `SEQ` 日志与 `OK`、`ERR` 回复。每次有限等待后检查新请求和截止时间。先核对日志序号，再投递结果给界面，使屏幕来不及绘制时仍有接收证据。[ESP-IDF UART 驱动](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/peripherals/uart.html)
- **用队列观察积压。** 命令和结果按值传递，超长行丢弃到下一换行并计数。第 4 周把每条日志的序号投到有界队列，队满就记一次失败，界面每次批量取出后只绘一次屏。只显示最新统计时，可改用长度为 1 的覆盖队列传快照，命令回复单独排队。

## 4. 一项可以重复的验收实验

1. Windows 模拟器每秒发送 100 行，从 `SEQ 000000` 到 `SEQ 005999`，持续 60 秒，同时响应按键产生的 `id` 请求。结束时保存实际发送行数。没有外部对端时，板内发生器可验证解析、队列和界面，记录中标明注入位置。
2. 在 ADV 接收处记录有效日志行、首末序号、缺失与重复数、UART 溢出次数。在界面处另记队列投递失败数和最大积压。实验中按键至少 20 次，同一次按键从扫描识别到对应画面提交均用板上时钟计时。
3. 在单任务版与双任务版各跑一次。两版使用相同的输入源、扫键周期、绘屏周期和调试日志设置。首轮目标为外部输入 6000 行、缺失 0、重复 0，按键到画面提交最大 150 ms。LCD 按周期合并显示。未达标时保留实测数字，调一个参数再跑。
4. `SEQ 000000` 加 LF 共 11 字节，8N1 每字节占 10 位。每秒 100 行的日志占单向 115200 bit/s 的约 9.5%。先测稳定负载，再固定绘屏耗时、逐档提高发送速率。安装 UART 驱动时启用事件队列，分别记录硬件 FIFO 溢出（`UART_FIFO_OVF`）、驱动接收缓冲满（`UART_BUFFER_FULL`）和应用队列投递失败，注明第一个出现的事件与随后观测到的序号缺口。[ESP-IDF 5.4.2 UART 事件](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/peripherals/uart.html)

**每次留一行记录**，包含日期、Git 提交、对端类型、输入速率、刷新周期、发送/接收行数、序号缺口、最大积压、按键最大延迟与日志位置。接入 FPGA 后，再对照它的 FIFO 满标志和 ADV 驱动、任务队列的计数，说明各由哪一端观察。[FPGA 外设与观测信号](fpga-uart-fifo.md)

## 5. 按岗位补外设驱动或消息通信

**MCU 驱动。** 用 ADV 板上的 TCA8418 键盘控制器练一次手册到 C 接口的转换。先通过 I²C 轮询读出待处理事件数及一次按下、释放。再改用任务通知，在 GPIO 中断中调用 `vTaskNotifyGiveFromISR()`，键盘任务从 `ulTaskNotifyTake()` 返回后读出积存的事件。给一个无应答地址发请求，记录错误码，随后恢复正确地址重测。有逻辑分析仪时，将总线地址和应答位与日志对齐。目标岗位明确要求 STM32 时，再在对应板型上用 USART 示例练轮询和中断。[TI 芯片手册](https://www.ti.com/lit/ds/symlink/tca8418.pdf) · [M5Stack 键盘驱动](https://github.com/m5stack/M5Cardputer/blob/master/src/utility/Keyboard/KeyboardReader/TCA8418.cpp) · [ESP-IDF 任务通知](https://docs.espressif.com/projects/esp-idf/en/v5.4.2/esp32s3/api-reference/system/freertos_idf.html) · [STM32CubeF4](https://github.com/STMicroelectronics/STM32CubeF4)

**机器人方向选修 micro-ROS。** 终端通过本地压测、X10 已接入 MAC 帧计数后，ADV 保留 UART 连接 FPGA，通过 Wi-Fi/UDP 向 Ubuntu 上的 Agent 发布 `/fpga/rx_frames`。用 `ros2 topic echo /fpga/rx_frames` 核对读数。停止 Agent 时，本地查询应继续可用，重启 Agent 后再验证话题恢复。[micro-ROS ESP-IDF 组件](https://github.com/micro-ROS/micro_ros_espidf_component)
