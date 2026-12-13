[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/External-LED-control.md)

# 通过电脑控制单色 LED

在 **Pin Config** 中分配 LED 引脚。进入 **LED/PWM → Mono LEDs**，在目标行勾选 **External**，再点击 **Write to device**。此时该行的 **Input №** 会停用。点击行首编号可测试对应 LED。下图中 LED 2 由电脑控制。

![Mono LEDs](../images/ui/leds.png)

## HID 输出报告

向第二个 HID 接口（Usage Page `0xFF00`，接口 1）发送 5 字节的输出报告。第 0 字节为报告 ID 6，第 1–4 字节为小端序位掩码。位 0 对应 LED 1，位 1 对应 LED 2，最多可控制 24 颗单色 LED。

以下 Python 示例使用 hidapi 和默认 VID/PID。掩码 `0x05` 对应 LED 1 和 LED 3。请先为这两行启用 **External**。

```python
import hid

# FreeJoy USB VID/PID
VID = 0x0483
PID = 0x5757

def set_freejoy_leds(led_mask):
    # Find the correct interface (Interface 1 for LEDs)
    target_path = None
    for device in hid.enumerate(VID, PID):
        if device['interface_number'] == 1:
            target_path = device['path']
            break

    if not target_path:
        print("FreeJoy interface 1 not found")
        return

    try:
        device = hid.device()
        device.open_path(target_path)

        # Report ID 6 + 4 bytes of bitmask (little-endian)
        report = [0x06] + list(led_mask.to_bytes(4, 'little'))
        device.write(report)
        device.close()
    except Exception as e:
        print(f"Error: {e}")

# Example: Turn on LEDs 1 and 3 (bitmask 0x05)
set_freejoy_leds(0x00000005)
```

[开始页](../README.md) | [上一级](LED的连接.md) | [English](../eng/External-LED-control.md)
