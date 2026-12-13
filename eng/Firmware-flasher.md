[Start page](../README.md) | [Previous level](../README.md)

If [FreeJoy firmware](Flashing-firmware.md) is already installed, you can update it over USB. [Back up your profile](Saving-and-loading-configuration.md) and open **Advanced Settings → Firmware flasher**. The screenshot shows the controller after it enters flasher mode.

![FreeJoy Flasher](../images/ui/flasher.png)

For loading new firmware you need to set your device into bootloader mode (it should appear in system as "FreeJoy Flasher" and LED should blink). There are two ways to do this:

### Entering bootloader mode from configurator

* Connect your device via USB;
* Go to "Advanced Settings" tab;
* Press "Enter Flasher Mode" button and wait until device reconnect as "FreeJoy Flasher" (it should take a few seconds)

### Entering bootloader mode by setting jumpers

If you cannot enter bootloader mode from configurator for some reason:

* Unplug your device from USB and other power sources;
* Set jumper BOOT1 (closest to the button on BluePill board) to position 1. It is important to keep BOOT0 in position 0:

![](../images/flasher_jumper.jpg)

* Plug your device to USB and make sure it is connected as "FreeJoy Flasher".

### Loading firmware

* Check that **FreeJoy Flasher** is selected and **Flash Firmware** is enabled.
* Click **Flash Firmware** and select the `.bin` file from the [FreeJoy firmware release](https://github.com/FreeJoy-Team/FreeJoy/releases).
* Confirm the file selection and wait for the progress bar to reach 100%.
* If you entered into bootloader mode by setting jumper return all jumpers to position 0 and replug your device.

After that your controller will have a new firmware and you can begin to configure it.

[Start page](../README.md) | [Previous level](../README.md)
