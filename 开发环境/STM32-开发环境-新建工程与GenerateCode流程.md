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

# STM32-开发环境-新建工程与GenerateCode流程

## 核心概念

- Generate Code 不是独立操作，前置流程：新建工程 → 选 MCU → 图形化配置 → 填工程信息 → 生成。
- 生成物：一整套 HAL 工程文件 + `.ioc` 配置文件（`.ioc` 记录了所有图形化配置，可随时改配重新生成）。
- Toolchain/IDE 决定工程格式：MDK-ARM V5 生成 Keil 工程（.uvprojx），STM32CubeIDE 生成其原生工程。
- 电路背景：C8T6 最小系统板载 LED 一般接 PC13（低电平点亮，具体以板子原理图为准）。

## HAL 用法

- 用户代码只能写在 `/* USER CODE BEGIN n */ ~ /* USER CODE END n */` 之间，重新生成时区域外的修改会被覆盖。
- 建议勾选 "Generate peripheral initialization as a pair of '.c/.h' files per peripheral"，外设初始化代码按文件拆分。

## 代码示例

最小验证代码（main.c 的 while(1) 内，PC13 板载 LED 闪烁）：

```c
while (1)
{
    HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);  // 翻转 PC13 电平
    HAL_Delay(500);                          // 延时 500ms
}
```

## 易错点

- 工程名/路径含中文或空格导致生成失败——必须纯英文路径。
- 选了 MDK-ARM 却没装 Keil，Open Project 无响应。
- 在 USER CODE 区域外写代码，CubeMX 重新生成后被清空。
- 修改配置后忘记重新点 GENERATE CODE（或 Ctrl+S），代码与 .ioc 不同步。

## 案例参考

- **场景**：学习者装好 CubeMX 6.19 但不知道 Generate Code 在哪里点。
- **关键结论**：按钮在 CubeMX 主界面右上角（绿色），但必须先完成"选芯片 → 配置 → Project Manager 填工程名/路径/工具链"才能生成；生成后点 Open Project 自动在 IDE 中打开工程。
- 前置笔记：[[STM32-开发环境-CubeMX与编译工具链的关系]]
