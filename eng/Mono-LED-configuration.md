[Start page](../README.md) | [Previous level](LED-connection.md)

## Mono LEDs connection

![L1](../images/L1.jpg)

FreeJoy allows you to connect the LEDs in a matrix and as single LEDs as shown in the figure. The value of the current limiting resistances is recommended to be calculated individually for the LEDs that you will use. You may want to use online calculator for this. At the same time, it should be taken into account that when all the LEDs in the line are turned on, the current flowing through them should not exceed 20 mA.

If you plan to turn on high-power LEDs, then you need to use the amplifier scheme as in the example [connecting RGB LEDs](RGB-LED-configuration.md).

The switching on of the LEDs can be mapped to the state of the logic button. In this case, you can additionally make the LED invert relative to the button state:

![Mono LEDs](../images/ui/leds.png)

Assign **LED Single** or LED matrix rows and columns in **Pin Config**. In **LED/PWM → Mono LEDs**, choose a source for each row and click **Write to device**.

* **Input №** selects a logical button. **Function** can invert its state.
* **[External](External-LED-control.md)** gives control to the computer (LED 2).
* **Timer** enables blinking. LED 3 uses **Timer 1**. Changing its interval affects every row using that timer.

[Start page](../README.md) | [Previous level](LED-connection.md)
