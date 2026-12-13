[开始页](../README.md) | [上一页](../README.md) | [English](../eng/Firmware-flasher.md)

已[刷入 FreeJoy 固件](Windows下刷写固件.md)的设备可以通过 USB 更新。请先[备份配置](保存和读取配置.md)，然后打开 **Advanced Settings → Firmware flasher**。下图显示设备进入引导加载模式后的状态。

![FreeJoy Flasher](../images/ui/flasher.png)

要使得控制板能够加载新的固件，你首先需要将你的控制板设置到bootloader模式（当设备处于bootloader模式时，设备会在电脑上被识别为“FreeJoy Flasher”，而且设备上的LED灯会闪烁）。进入bootloader模式有两种方法：

### 使用FreeJoy配置程序进入bootloader模式

* 使用USB线将设备连接到电脑上；
* 选择FreeJoy配置程序中的“Advanced settings”选项卡；
* 点击“Enter Flasher Mode”按钮，然后等待设备重新连接，被重新识别为“FreeJoy Flasher”（这个过程应该需要几秒钟）。

### 通过设置控制板跳线进入bootloader模式

如果你因为一些原因无法使用FreeJoy配置程序进入bootloader模式的话：

* 拔下设备的USB线和其它电源；
* 将跳线BOOT1（靠近BluePill板子底部）设置到位置1。同时需要注意把BOOT0跳线设置在位置0。

![](../images/flasher_jumper.jpg)

* 将设备通过USB线连接到电脑，确保被识别为“FreeJoy Flasher”。

### 加载固件

* 确认设备列表中已选中 **FreeJoy Flasher**，且 **Flash Firmware** 按钮可用。
* 点击 **Flash Firmware** 并从 [FreeJoy 固件压缩包](https://github.com/FreeJoy-Team/FreeJoy/releases)中选择 `.bin` 文件。
* 确认选择文件，等待进度条达到 100%。
* 如果你是通过设置跳线进入bootloader模式的话，将所有的跳线还原到位置0，并且重新连接设备。

这之后你的控制板就有了新的固件，你可以开始配置它了。

[开始页](../README.md) | [上一页](../README.md) | [English](../eng/Firmware-flasher.md)
