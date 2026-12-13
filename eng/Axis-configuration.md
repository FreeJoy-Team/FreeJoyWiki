[Start page](../README.md) | [Previous level](Axes-connection.md)

## Assignment of logical axes:

![Axes Config · X, Y, Z](../images/ui/axes.png)

In **Axes Config**, choose an **Axis source** for each game axis (X, Y, Z, Rx, Ry, Rz, Slider 1, Slider 2). Expand **Show extended settings** for channel, filter and deadband controls. Clear **Output** to hide an axis from the game.

* **X** uses the signal pin of a [potentiometer](Potentiometer-connection.md) or [Hall sensor](Hall-sensors-connection.md). The example uses A7.
* **Y** uses the SPI chip select (CS) pin of a [TLE5010/5011](TLE501x-connection.md), [MLX90393](MLX90393-connection.md) or [MCP32XX](Connecting-analog-axes-to-MCP320x.md). Here CS is A15. Channel 1 is the second channel because numbering starts at zero.
* **Z** uses I2C. Set **I2C address** for the [AS5600](AS5600-connection.md) or [ADS1115](Connecting-analog-axes-to-ADS1115.md). Here the ADS1115 uses address 01 and channel 0. Match the address to the ADDR wiring.
* For a multi-channel sensor or [encoder](Encoders-connection.md), enter the number in **Chanel/Encoder**.

**Raw** shows the sensor reading. **Out** shows the processed value from the controller. Click **Write to device** before testing the bars.

## Calibration

1. Click **Calibrate** and move the control through its full range in both directions. Check **Minimum** and **Maximum** and click **Stop & Save**.
2. For a pedal with no neutral position, clear **Center**. For a wheel or stick, return to neutral and click **Set Center** to capture the current position.
3. Click **Write to device**. Check both endpoints and the centre on the **Out** bar.

If a TLE5011 reading jumps from maximum to minimum during smooth travel, open **Show extended settings**. Try **Offset** at 180°, write and retest. Adjust in 15° increments if necessary, then recalibrate.

## Additional axis settings:
The following settings are available in the field of each logical axis:
* Inverted - inverts the logical axis (the axis will be adjusted in the opposite direction);
* Resolution - resolution of the axis in bits. Moreover, the number of samples per axis movement range will be 2 to the extent indicated in the Resolution field. For analog axes, as a rule, values ​​of no more than 12 make sense. For digital sensors, you can increase the resolution to 16 (65536 samples);
* Dynamic deadband - setting for the axis of the dynamic deadband. The dynamic deadband value is indicated in the Deadband field below. In this case, changes in the value of the axis n will not be taken into account by a value not exceeding the value of the Deadband field. To eliminate axis jitter, it makes sense to gradually increase the values ​​of the dynamic meter zone (not forgetting to write the configuration to the controller each time the value is changed) until the values ​​of the logical axis cease to change spontaneously in the absence of movement of the physical axis. When the “Dynamic deadband” box is unchecked, the specified deadband size is applied to the central deadband;
* Filter - a slider that allows you to specify an axis filter. It can be: Off, Level1 ... Level 7. Moreover the higher the filter value the greater the lag of the change in the values ​​of the logical axis behind the physical axis, so for critical axes it is not recommended to set the filter to a value higher than Level 3;
* Prescaler - you can set this value from 1% to 255% to scale your axis output;

## Combining axes

Expand **Show extended settings** and choose a **Function** and a second logical axis in **Function axis**. **None** keeps the input independent. **Equal** copies the other axis. **Plus** adds the inputs and **Minus** subtracts the second from the first.

For two pedals on a shared axis, enable **Center** and choose **Minus**. Equal pressure should give neutral. Write to the device and check **Out** with each pedal and with both together. When adding axes, check for early saturation.

Here A is the current input and B is the second axis. The table shows the result before range limiting. Division truncates towards zero.

| Function | Center on | Center off |
| --- | --- | --- |
| Plus | `A + B` | `A + B + 32767` |
| Minus | `A / 2 - B / 2` | `A - B - 32767` |
| Equal | `B` | `B` |

## Buttons for axis functions

It is possible to set up to 3 buttons for each axis for these functions:

* Down - decrement axis value by value 32768/Step div
* Up - increment axis value by value 32768/Step div
* Reset - reset axis value modificatioin
* Center - set current raw axis value as output 0 value
* Function enable - enable combined axes function for this axis
* Prescale enable - enable prescaler for this axis

It is also possible to configure [converting the movement of axes to button presses](Axis-to-buttons-function.md)

## Response curves

![Axes Curves](../images/ui/curves.png)

In **Axes Curves**, click an axis thumbnail. Hold Ctrl or toggle **Ctrl** above the profiles to select multiple axes. Drag points vertically. Flatten the middle for finer control near neutral.

* Click a graph under **Curve profiles** to apply that shape to the selected axes.
* **Set** replaces that slot with the current curve. Profiles are stored on your computer.
* The circular arrow restores the original preset. Use **Write to device** to send the edited axes to the controller.

[Start page](../README.md) | [Previous level](Axes-connection.md)
