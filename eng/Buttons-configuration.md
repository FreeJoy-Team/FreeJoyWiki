[Start page](../README.md) | [Previous level](Buttons-connection.md)

# Map buttons

Write the pin assignments to the controller and open **Button Config**. **Physical buttons** highlights the active input in turquoise. Each row in **Logical buttons** defines an action for the game.

![Button Config · Timer settings](../images/ui/buttons.png)

1. Enter the input number in **Physical**. Zero clears the link. To learn it automatically, enable **Automatically set physical button when pressed**, click the number field and press the button on the controller.
2. Choose a **Function**. One input can drive several rows. For separate switch commands, use the same physical number with **Toggle switch ON** in one row and **Toggle switch OFF** in another.
3. Click **Write to device**. Test which logical rows light up as you press and release the button.

Expand **Timer settings** at the bottom. **Debounce timer** filters contact bounce. **Timer 1–3** supply the intervals for the **Delay timer** and **Press timer** columns.

## Button functions

| Function | Behaviour |
| --- | --- |
| **Button normal** | The button stays active while the switch is closed. |
| **Button toggle** | One press turns the action on, the next turns it off. |
| **Toggle switch ON/OFF** | Sends a pulse on either transition. **ON** pulses on closing and **OFF** on opening. |
| **POV** | Use the same POV number for all directions on a hat. **Center** handles the centre contact on hats such as the Alps RKJX. |
| **Radio button 1–4** | Each group starts with its first button active. Selecting another releases the previous one. These buttons can act as Shift modifiers. |
| **Sequential button** / **Sequential toggle** | Use one physical number in several rows. Each press advances to the next row and sends a pulse (**button**) or holds it until the next press (**toggle**). |
| **Encoder A**, **Encoder B** | The two channels of a [rotary encoder](Encoders-connection.md). |

**Invert** swaps the pressed and released states. **Disable** hides the logical button from the game. **Delay timer** delays activation and **Press timer** sets the pulse length.

### Shift

For example, enter logical button 4 in **Shift 1** at the top. Assign physical button 1 to two rows. Leave a dash in **Shift** on the first row and choose **Shift 1** on the second. While button 4 is active, input 1 triggers the second row. Otherwise it triggers the first.

On Windows, run `joy.cpl` and check the controller properties. For more than 32 buttons, try [VKB Btn Tester](../3rd-party/software/).

[Start page](../README.md) | [Previous level](Buttons-connection.md)
