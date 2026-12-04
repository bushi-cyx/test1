---
tags:
  - stm32
  - hal
  - 调试
  - swd
created: 2026-12-02
updated: 2026-12-02
status: 学习中
---

# STM32-调试-SWD调试接口与SWDIO-SWCLK

## 核心概念

- SWD（Serial Wire Debug）是 ARM 的两线调试协议：**SWCLK（PA14）= 时钟/节拍器**，每位数据在时钟沿被采样；**SWDIO（PA13）= 双向数据线**，所有命令与数据在同一根线上分时双向传输（turnaround 线权交接）。
- 对比 JTAG（5 线，F103 占 PA13/14/15+PB3/PB4）：SWD 省 3 根引脚，是小封装芯片默认选择。
- **调试单元独立于 CPU**：SWD 直接访问芯片硬件调试模块，CPU 程序不参与也拦不住；CPU 死机不影响连接（前提是引脚未被程序抢走）。烧录、在线调试、擦除都走这两根线。
- IDCODE（如 0x1BA01477）是调试单元的"身份证号"，SW Device 窗口读到它 = 两线物理与协议层面全部通畅。
- PA13/14 内部有"多路开关"：复位时拨在调试档，程序把其配为 GPIO 即被拨走、SWD 死亡。
- **CubeMX 的 SYS→Debug 选项本质**：Serial Wire = 占用并锁定 PA13/14，杜绝被分配为 GPIO；No Debug = 解除锁定，给误用开门（No Debug 本身不改硬件，危险来自后续引脚被分配）。

## HAL 用法

不涉及 HAL 函数。配置入口：Pinout & Configuration → System Core → SYS → Debug → 选 Serial Wire。选后引脚图上 PA13/14 显示 SWDIO/SWCLK 且拒绝任何 GPIO 分配。

## 代码示例

无代码。验证三动作：切换 Debug 选项观察引脚图变化；烧录后 SW Device 读 IDCODE；进阶用 Keil F5 在线调试（断点/单步/看变量）。

## 易错点

- 新建工程忘了选 Serial Wire，之后又手滑把外设配到 PA13/PA14 → 下载一次后永远连不上（"按住复位才能烧"的典型成因）。
- 误以为 No Debug 是"关闭某个耗电功能"——它只是解除引脚保护。
- 以为 CPU 死机就没法救了——调试单元独立于 CPU，connect under reset 可救命。
- 为省引脚想去掉 SWD——量产成品才考虑，开发阶段永远保留。

## 案例参考

- **场景**：按键例程烧录一次后，必须一直按住复位键才能再次烧录；经查 CubeMX 中 SYS→Debug 误选 No Debug，外设配置波及 PA13/14。
- **关键结论**：改为 Serial Wire 后根治。SWD 两线的角色、调试单元独立性与"多路开关"机制；Serial Wire 的引脚锁定是防呆设计。
- 方法论：本案是[[STM32-调试-变量隔离与最小化复现]]的完整实践（单变量修改 + 因果确认）。
- 相关笔记：[[STM32-开发环境-STLink下载失败排查]]
