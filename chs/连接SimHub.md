[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/Connect-to-SimHub.md)

# 连接 SimHub

在 **Pin Config** 中设置 A10 的[灯带类型](ARGB-LED的连接.md)。在 **LED/PWM** 中选择 **SimHub**，设置灯珠数量（固件 1.8.0 最多 50 颗，1.7.3 最多 20 颗），然后点击 **Write to device**。

示例配置使用 **5 颗灯珠**。导入后，请将 SimHub 中的灯珠数量设为与 FreeJoy 的 **LEDs count** 相同。数据中断时，固件 1.8.0 保留最后一个完整帧，并继续处理按键和编码器。通过 USB 升级前，请先读取设备配置并保存为 .cfg 文件。引导程序可能会擦除设置。

在 SimHub 中打开 **Devices → Import device from file** 并导入 [FreeJoy.shdevice](../3rd-party/FreeJoy.shdevice)。在 **USB PID/VID configuration** 中填写与 **Advanced Settings** 一致的 VID、PID，并核对灯珠数量。效果设置请参阅 [SimHub LED 编辑器指南](https://github.com/SHWotever/SimHub/wiki/LED-Editor-guide)。

![SimHub](../images/SH1.jpg)

[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/Connect-to-SimHub.md)
