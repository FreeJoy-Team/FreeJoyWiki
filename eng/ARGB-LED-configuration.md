[Start page](../README.md) | [Back](LED-connection.md)

# WS2812B and PL9823 addressable LEDs

The wiring example uses A10 with a 1 kΩ pull-up to 5 V on the data line.

![A10](../images/LARGB1.jpg)

1. In **Pin Config**, set A10 to **LED WS2812b** or **LED PL9823**. If unavailable, check whether A8 is assigned to **LED PWM** or **Fast Encoder**.
2. Open **LED/PWM → RGB LEDs**. Set **LEDs count** to the strip length (up to 50 LEDs, including SimHub on firmware 1.8.0. Firmware 1.7.3 supports up to 20 in SimHub mode).
3. In **Static Color** or **Flow**, select one or more LEDs. Pick a colour on the wheel, click a palette cell or enter **Red**, **Green** and **Blue** values. **Value** adjusts the brightness of this colour.

![RGB](../images/ui/argb.png)

## Effects and preview

* **Static Color** keeps each assigned colour in place.
* **Flow** moves colours one position per step. The last colour wraps to the first LED. Editing shows the starting order again.
* **Rainbow** cycles through the spectrum. Adjust **RB brightness** for this effect. Switch back to **Static Color** to see your manually assigned colours again.
* **[SimHub](Connect-to-SimHub.md)** lets external software control the strip. Manual colour editing is disabled in this mode and in **Rainbow**.

Preview **Flow** and **Rainbow** in the editor. A shorter **Effect interval** in milliseconds speeds up the effect. With eight LEDs and a 200 ms interval, one full **Flow** rotation takes 1.6 seconds. Click **Write to device** to apply the settings to the controller.

## Link an LED to a button

In **Static Color** or **Flow**, right-click an LED and enter the [logical button](Buttons-configuration.md) number. **Invert state** reverses when it lights up. Zero removes the binding.

![Logical button state](../images/ui/led-button.png)

[Start page](../README.md) | [Back](LED-connection.md)
