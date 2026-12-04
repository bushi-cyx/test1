---
tags:
  - stm32
  - hal
  - gpio
created: 2026-11-19
updated: 2026-11-19
status: 学习中
---

# STM32-GPIO-输入输出模式

## 核心概念

- GPIO = 通用输入输出引脚，芯片与外部世界交互的最基本通道；同一时刻只能是输入或输出之一。
- **推挽输出**：内部上管（接 VDD）下管（接 GND）互补动作，高/低电平都有驱动能力（约 ±20mA），LED、普通控制用。
- **开漏输出**：只有下拉能力，高电平靠外部上拉电阻；多个开漏可并联"线与"，是 IIC 总线的基础。
- **上拉/下拉输入**：内部几十kΩ电阻给引脚一个确定默认电平；浮空输入悬空易受干扰，读数飘忽。
- **板载 LED 低电平点亮**：LED+限流电阻串在 VDD 与 PC13 之间，输出低电平时灌电流，灯亮。
- 机械按键抖动 5~15ms，需软件消抖（延时再确认）。
- **时钟门控**：STM32 每个外设默认时钟关闭省电，操作前必须 `__HAL_RCC_GPIOx_CLK_ENABLE()` 使能对应 GPIO 时钟。

## HAL 用法

- `HAL_GPIO_WritePin(GPIOx, PIN, GPIO_PIN_SET/RESET)`：直接写输出电平。
- `HAL_GPIO_TogglePin(GPIOx, PIN)`：读输出寄存器取反写回。
- `HAL_GPIO_ReadPin(GPIOx, PIN)`：读真实电平，返回 GPIO_PIN_SET/RESET；读的不是"你写的值"。
- CubeMX 生成的 `MX_GPIO_Init()`：使能时钟 → 填 GPIO_InitTypeDef（Pin/Mode/Pull/Speed）→ HAL_GPIO_Init。
- CubeMX 输出配置项含义：初始电平（Output Level）、翻转速度（Speed，点灯 2MHz 足够，高速信号才用 50MHz）、上下拉（输出一般 NOPULL）。

## 代码示例

按键（接 GND，PB1 上拉输入）翻转板载 LED（PC13）：

```c
while (1)
{
    if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET)
    {
        HAL_Delay(20);                              // 消抖
        if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET)
        {
            HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
            while (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET) {} // 等松手防连发
        }
    }
}
```

## 易错点

- 忘记开外设时钟（手写代码时第一坑；CubeMX 生成则自动）。
- 对输入模式引脚调用 WritePin，无效。
- 按键用上拉输入却按"读到 1 = 按下"判断（接上拉+接 GND 的按键是读到 0 才按下）。
- 输出速度盲目选 50MHz：增加干扰与功耗，无意义。
- 不消抖、不等松手，导致一次按键触发多次。

## 案例参考

- **场景**：学习者确认工具链为 CubeMX + Keil，开始第一课 GPIO。
- **关键结论**：推挽/开漏/上拉/浮空四种模式的电路直觉；PC13 低电平点亮原因；ReadPin 读真实电平；时钟门控概念首次出现。
- 相关笔记：[[STM32-开发环境-新建工程与GenerateCode流程]]
