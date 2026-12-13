[Start page](../README.md) | [Previous level](Buttons-connection.md)

# Encoders connection:

It is possible to connect up to 15 low-resolution encoders and 1 high-resolution to FreeJoy controller.

High-resolution encoders should be connecter to A8 and A9 pins of the controller as "Fast Encoder".

Incremental encoders such as the PEC11R encoder can be connected as low-resolution encoders through buttons pins. Encoders of this production line differ in resolutions (12, 18, 24 pulses per revolution) can be produced with detentions (tactile change in the rotation force of the knob) and without them and can have either do not have a button to press.

The options for connecting low-resolution encoders with a button are shown in the figure below:

![](../images/E1.jpg)

Here, the E1 encoder is connected to the button matrix, the E2 and E3 encoders use the low (Button to Gnd) and high (Button to Vcc) voltage levels as the signal type respectively. Also encoders can be connected to [shift registers](Connecting-buttons-to-shift-registers.md).

## Encoder setup

In [Button Config](Buttons-configuration.md), assign **Encoder A** and **Encoder B** to inputs 1 and 2. Use a separate **Button normal** row for the push switch (input 3 here).

![Button Config · Encoder A / B](../images/ui/encoder-buttons.png)

In **Encoders**, check the input pair and choose **Encoder type**. Write to the device. Opposite directions should trigger different logical buttons. If the game misses steps, increase **Button Config → Timer settings → Encoder press timer**. Reduce it if pulses merge.

With firmware 1.8.0, start with **Encoders polling** at 500 µs and **Buttons polling** at 2500 µs in **Button Config → Timer settings**. Encoder inputs are scanned independently. Turn the knob one detent at a time in each direction. Try **1x** for extra steps, then **2x** or **4x** if a detent produces too few. Each full A/B cycle produces 1, 2 or 4 steps respectively. For fast turns, shorten the press timer if the game receives delayed clicks. Up to four steps can wait in the queue for each encoder. Steps older than 250 ms expire. Axis counts update immediately.

![Encoders](../images/ui/encoders.png)

To [drive an axis](Axis-configuration.md), set **Axis source** to **Encoder** and select encoder 1–15 in the extended settings. The fast encoder on A8 and A9 uses number 0 and drives an axis only.

### Fast encoder as a steering axis

![Axes Config · Encoder 0](../images/ui/encoder-axis.png)

This separate example uses A8 and A9 as **Fast Encoder** and logical button 1 as a centring switch. In **Axes Config**, select **Encoder**, check **Show extended settings** and set **Chanel/Encoder** to 0. Assign **Button 1** to the logical button and select **Center**. The example uses limits of −750 and +750. Measure the actual travel for your encoder and gearing. Write the settings, put the wheel at neutral and press the centring switch.

[Back to buttons](Buttons-connection.md)
