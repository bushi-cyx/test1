---
tags:
  - stm32
  - hal
  - 开发环境
  - cubemx
created: 2026-11-19
updated: 2026-11-19
status: 学习中
---

# STM32-开发环境-CubeMX与编译工具链的关系

## 核心概念

- **STM32CubeMX** 是 ST 官方的图形化配置工具：负责在图形界面上分配引脚、配置外设参数、设置时钟树，最终**生成 C 语言初始化代码**和 `.ioc` 工程文件。
- **CubeMX 本身不能编译代码**。它只是"代码生成器"，真正的编译、下载、调试必须交给 **IDE / 工具链**。
- 常见两种使用模式：
  - **一站式**：STM32CubeIDE（CubeMX 集成在 IDE 内部，免费，新手友好）。
  - **分开用**：CubeMX + Keil MDK（业界主流，CubeMX 生成后导出 MDK-ARM 工程，在 Keil 中编译下载）。
- ST 已停止标准库更新，官方主推 HAL 库 + CubeMX 路线。

## HAL 用法

本节不涉及 HAL 函数。CubeMX 生成的代码入口是 `main.c`，用户代码应写在标记了 `/* USER CODE BEGIN n */` 与 `/* USER CODE END n */` 注释对之间，否则重新生成时会被覆盖。

## 代码示例

暂无（本节为工具链概念）。

## 易错点

- 以为装了 CubeMX 就能编译下载——实际它只是"设计师"，施工（编译）要靠 IDE。
- 在 `USER CODE` 注释区域外手写代码，CubeMX 重新生成时会被清掉。
- CubeMX 大版本与小版本兼容：高版本可打开低版本 `.ioc`，低版本打不开高版本。

## 案例参考

- **场景**：学习者只安装了 STM32CubeMX 6.19，不确定自己的使用模式，询问"一站式和分开用有什么区别"。
- **关键结论**：CubeMX = 图形化配置 + 代码生成，编译必须靠 IDE；两种主流模式是 CubeIDE 一站式与 Keil + CubeMX 分开用，跟学的 CSDN 教程（HAL 库 CubeMX 系列）走的是后者。
- 教程大纲：安装 → GPIO 点灯 → 外部中断 → UART → 看门狗 → 定时器中断 → PWM → 输入捕获 → ADC → DAC → DMA → IIC → SPI。
