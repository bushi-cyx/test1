---
tags:
  - stm32
  - hal
  - 调试
  - 方法论
created: 2026-12-02
updated: 2026-12-02
status: 学习中
---

# STM32-调试-变量隔离与最小化复现

## 核心概念

- **变量隔离法（最小化复现）**：功能异常时列出所有嫌疑人（硬件接线 / 外设配置 / 代码逻辑），通过删减代码把其他变量清零，一次只验证一个假设。
- **LED 当调试显示屏**：没有串口和调试器的阶段，让 LED 直接映射引脚/变量状态（亮=1、灭=0，或不同闪烁频率表示不同分支），是最低成本的观测手段。
- 功能异常排查三分支：A 物理接线（接没接、哪个脚、到哪）→ B CubeMX 配置（引脚号、模式、上下拉、是否重新生成）→ C 代码逻辑（条件方向、代码位置、死循环卡死）。

## HAL 用法

- 状态映射调试模板：`if (HAL_GPIO_ReadPin(...) == GPIO_PIN_RESET) HAL_GPIO_WritePin(..., GPIO_PIN_RESET); else ...SET;`
- 注意板载 LED 低电平点亮（PC13），"写 SET"反而是灭灯，映射方向别搞反。

## 代码示例

按键状态直接映射到 LED（无任何逻辑，用于隔离硬件/配置嫌疑）：

```c
while (1)
{
    if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET)
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);  // 按下→亮
    else
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);    // 松开→灭
}
```

## 易错点

- 代码写在 while(1) 外层的 USER CODE 2 区域，只执行一次，看似"没反应"。
- 配置改了没重新 GENERATE CODE，烧的还是旧固件。
- CubeMX 配的和实际接线的引脚号不一致（手滑点错引脚）。
- 按键接到 3.3V（下拉逻辑）却按"读到 0=按下"写代码，判断方向整体反了。
- 引脚悬空未配上下拉，读数乱跳或恒为某值。

## 案例参考

- **场景**：按键翻转 LED 例程烧录成功、LED 硬件确认正常，但按键无反应。
- **关键结论**：按 A→B→C 顺序隔离；先用"直接映射"代码区分硬件层还是软件层；现象四分支表（无反应常亮/常灭/狂闪/正常）直接指向原因。
- 后续实战：排查 SYS→Debug 误选 No Debug 导致的 SWD 失效，是本法完整实践（单变量修改 + 因果确认）。
- 相关笔记：[[STM32-GPIO-输入输出模式]]、[[STM32-调试-SWD调试接口与SWDIO-SWCLK]]
