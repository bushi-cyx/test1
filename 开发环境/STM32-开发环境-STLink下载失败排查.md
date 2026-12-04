---
tags:
  - stm32
  - hal
  - 开发环境
  - stlink
  - 调试
created: 2026-12-02
updated: 2026-12-02
status: 学习中
---

# STM32-开发环境-STLink下载失败排查

## 核心概念

- 下载链路分三段：电脑↔ST-Link（USB）、ST-Link↔芯片（SWD 四线）、芯片本身（供电、BOOT）。任一环节断都报 "No target connected"。
- "Flash Download failed - Target DLL has been cancelled" 是前者的连锁报错，治前者即愈。
- **SWD 四线**：SWDIO(PA13)、SWCLK(PA14)、GND、3.3V(VTref)。
- VTref 原理：ST-Link 通过该引脚读取目标板供电电压，兼作"目标存在检测"；不接则判定无目标。最小系统板常由 ST-Link 经此线供电。
- BOOT0 跳线：0=从 Flash 启动（正常运行），1=从系统存储器启动（出厂烧录模式）。
- **分段定位法**：先看报错具体字样缩小范围——"No St-Link detected"=电脑到 ST-Link 这段断了；"No target connected"=ST-Link 活着但芯片无应答。
- **SWD 引脚身兼两职**：PA13/PA14 默认是调试口，但程序运行后可将其配为普通 GPIO 或让芯片进低功耗，二者都会"杀死"SWD。症状特征：**必须按住复位键才能连接/烧录**（复位态调试口始终可用，connect under reset 原理）。

## HAL 用法

不涉及 HAL。诊断入口：Keil → Options for Target(魔术棒) → Debug → ST-Link Debugger → Settings → SW Device 区域：
- 显示 IDCODE（如 0x1BA01477）→ 链路正常。
- 显示 No target connected → 硬件链路或芯片状态问题。

## 代码示例

无（工具链故障排查）。

## 易错点

### 初级排查
- 四线少接 3.3V/VTref（最高频原因），板子电源灯不亮。
- BOOT0 跳线错插 1，或跳线帽接触不良。
- CubeProgrammer / ST-LINK Utility 占用 ST-Link，Keil 连不上。
- 驱动未装（设备管理器黄色感叹号）。
- 山寨 ST-Link 走 USB 扩展坞不稳定。

### 深度排查（初级项全过后）
- **杜邦线内部断裂**（外观不可见，嫌疑最大）：整组更换，或用万用表蜂鸣档逐根测通断。
- **排针虚焊/冷焊**（手工焊板高发）：目视焊点，做"摇摆测试"。
- **假芯片/兼容片**：丝印 CS32/GD32/CH32 开头为兼容片，个别批次 SWD 行为有怪癖（常表现为必须 connect under reset）。
- **运行中的固件杀死 SWD**（"按住复位才能烧"的典型病因）：
  - 程序把 PA13/PA14 配成了普通 GPIO（检查：按键等外设是否错接这两脚；CubeMX 引脚图上它们应显示 SWDIO/SWCLK；System Core → SYS → Debug 应选 Serial Wire）；
  - 程序使芯片进入低功耗模式；
  - 对策：根治=消除引脚占用；共存=ST-Link RST 线接板子 NRST + Keil Settings 里 Reset 选 HW RESET（自动化 connect under reset）。

## 案例参考

- **场景一**：Keil 报 "No target connected"，四线/驱动/USB/正版 ST-Link 均确认正常。
  - **关键结论**：分段定位后嫌疑为杜邦线内部断/BOOT0/虚焊/兼容片/芯片状态。
- **场景二**：连接恢复后，烧录需一直按住复位键才能成功。
  - **关键结论**：症状指向"运行中的固件杀死 SWD"——优先查按键是否错接 PA13/PA14、CubeMX 中 PA13/14 是否被配成 GPIO、SYS→Debug 是否为 Serial Wire；排除后怀疑兼容片，用 RST 接 NRST + HW RESET 共存。
- **实际结局**：根因是 CubeMX 中 SYS→Debug 误选 No Debug，外设配置波及 PA13/14；改 Serial Wire 后根治。
- 相关笔记：[[STM32-系统-BOOT引脚与启动模式]]、[[STM32-调试-SWD调试接口与SWDIO-SWCLK]]、[[STM32-调试-变量隔离与最小化复现]]
