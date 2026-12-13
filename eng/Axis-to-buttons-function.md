[Start page](../README.md) | [Back](Axes-connection.md)

# Turn axis positions into buttons

1. Select and calibrate the source in [Axes Config](Axis-configuration.md). The example uses X on A0.
2. Set **Buttons from axes** and drag the handles below **Raw**. This example uses four zones with boundaries at 0, 64, 128, 192 and 255. You can define up to 12 zones per axis.

![Axes Config · Buttons from axes](../images/ui/zones.png)

3. Click **Write to device**. Open [Button Config](Buttons-configuration.md) and move the lever through its range. Each zone produces one physical button. Note which numbers light up and map them to logical rows.

![Button Config · 1–4](../images/ui/zone-buttons.png)

4. Write the new mappings. Leave **Output** enabled to send both the axis and the buttons to the game. If a button flickers near a boundary, adjust **Timer settings → Axes to buttons timer**.

[Start page](../README.md) | [Back](Axes-connection.md)
