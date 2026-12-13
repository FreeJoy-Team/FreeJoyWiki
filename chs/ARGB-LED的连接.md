[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/ARGB-LED-configuration.md)

# WS2812B 和 PL9823 可寻址 LED

下图使用 A10 作为数据引脚，数据线通过 1 kΩ 电阻上拉至 5 V。

![A10](../images/LARGB1.jpg)

1. 在 **Pin Config** 中将 A10 设为 **LED WS2812b** 或 **LED PL9823**。如果无法选择，请检查 A8 是否用作 **LED PWM** 或 **Fast Encoder**。
2. 打开 **LED/PWM → RGB LEDs**。在 **LEDs count** 填写灯珠数量（最多 50 颗，固件 1.8.0 的 SimHub 模式也支持 50 颗。固件 1.7.3 的 SimHub 模式最多支持 20 颗）。
3. 在 **Static Color** 或 **Flow** 模式下选择一颗或多颗灯珠。使用色轮、色板或输入 **Red**、**Green**、**Blue** 数值来设置颜色。**Value** 调整所选颜色的亮度。

![RGB](../images/ui/argb.png)

## 效果与预览

* **Static Color** 保持每颗灯珠的指定颜色。
* **Flow** 每步将颜色向后移动一格，最后一颗的颜色回到第一颗。编辑时会再次显示初始顺序。
* **Rainbow** 自动循环显示彩虹色。用 **RB brightness** 调整彩虹亮度。切回 **Static Color** 后可以再次看到手动设置的颜色。
* **[SimHub](连接SimHub.md)** 由外部软件控制灯带。此模式和 **Rainbow** 模式下无法手动选色。

编辑器可预览 **Flow** 和 **Rainbow**。**Effect interval** 的毫秒数越小，变化越快。8 颗灯珠的间隔设为 200 毫秒时，**Flow** 转一圈需要 1.6 秒。点击 **Write to device** 将设置写入控制器。

## 绑定按键

在 **Static Color** 或 **Flow** 模式下，右键点击灯珠并输入[逻辑按键](按键配置.md)编号。**Invert state** 可反转点亮条件。填 0 可取消绑定。

![Logical button state](../images/ui/led-button.png)

[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/ARGB-LED-configuration.md)
