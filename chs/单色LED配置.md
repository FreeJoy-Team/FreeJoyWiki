[开始页](../README.md) | [上一页](./LED的连接.md) | [English](../eng/Mono-LED-configuration.md)

## 单色LED的连接

![L1](../images/L1.jpg)

像图中显示的，FreeJoy支持连接LED矩阵，也支持单个LEDs。建议为每个LEDs单独计算限流电阻的阻值。你可以使用在线计算器计算。同时需要考虑到当一根线上的所有LEDs点亮时，流过它们的电流应当不超过20 mA。

如果你打算使用高功率LEDs，那么你需要使用"[RGB LED的连接](./RGB-LED的连接.md)"这个例子中的放大器方案。

可以用LEDs的亮灭映射逻辑按键的状态。这样，你可以使得LED根据按键的状态改变亮灭状态：

![Mono LEDs](../images/ui/leds.png)

在 **Pin Config** 中分配 **LED Single** 或 LED 矩阵的行和列。在 **LED/PWM → Mono LEDs** 中设置每行的输入源，然后点击 **Write to device**。

* **Input №** 指定逻辑按键编号。**Function** 可以反转状态。
* **[External](外部控制LED.md)** 交由电脑控制（图中为 LED 2）。
* **Timer** 启用闪烁。LED 3 使用 **Timer 1**。修改间隔会影响所有使用同一定时器的行。

[开始页](../README.md) | [上一页](./LED的连接.md) | [English](../eng/Mono-LED-configuration.md)
