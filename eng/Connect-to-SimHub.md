[Start page](../README.md) | [Previous level](LED-connection.md)
## Connecting FreeJoy to SimHub:

In **Pin Config**, assign the [strip type](ARGB-LED-configuration.md) to A10. In **LED/PWM**, select **SimHub**, set the count (up to 50 LEDs with firmware 1.8.0, or 20 with 1.7.3) and click **Write to device**.

The sample profile uses **5 LEDs**. After importing it, match the count in SimHub to **LEDs count** in FreeJoy. Firmware 1.8.0 keeps the last complete frame on the strip while waiting for more data. Buttons and encoders remain active. Before updating over USB, read the device and save a .cfg backup. The bootloader can erase your settings.

In SimHub, on the left, select "Devices," click "Import device from file," and select the [FreeJoy.shdevice](../3rd-party/FreeJoy.shdevice) file. In the "USB PID/VID configuration" tab, configure the VID/PID as in the FreeJoy configurator and the number of LEDs.
For instructions on configuring SimHub, see its [wiki](https://github.com/SHWotever/SimHub/wiki/LED-Editor-guide)

![SH1](../images/SH1.jpg)

[Start page](../README.md) | [Previous level](LED-connection.md)
