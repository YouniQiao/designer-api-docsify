# ProtocolType

```TypeScript
enum ProtocolType
```

Enumerates the protocol types for communication between an HID device and an HID host.

**Since:** 23

<!--Device-hid-enum ProtocolType--><!--Device-hid-enum ProtocolType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## PROTOCOL_BOOT_MODE

```TypeScript
PROTOCOL_BOOT_MODE = 0
```

Compatible mode. Ensures that the device can be identified as a basic input device during system startup and on all platforms. This mode provides the best compatibility but limited capabilities, and is suitable for simple peripheral development such as keyboards and mice.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ProtocolType-PROTOCOL_BOOT_MODE = 0--><!--Device-ProtocolType-PROTOCOL_BOOT_MODE = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## PROTOCOL_REPORT_MODE

```TypeScript
PROTOCOL_REPORT_MODE = 1
```

Complete report protocol mode, which allows the device to use the complete HID descriptor and all report types. This mode is suitable for complex peripherals that require rich capabilities and custom data formats, such as gamepads and touchscreens.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ProtocolType-PROTOCOL_REPORT_MODE = 1--><!--Device-ProtocolType-PROTOCOL_REPORT_MODE = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
