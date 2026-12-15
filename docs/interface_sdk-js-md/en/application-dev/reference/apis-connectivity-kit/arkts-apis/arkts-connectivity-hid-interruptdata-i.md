# InterruptData

```TypeScript
interface InterruptData
```

Describes the interrupt data received from an HID host.

**Since:** 23

<!--Device-hid-interface InterruptData--><!--Device-hid-interface InterruptData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## data

```TypeScript
data: Uint8Array
```

Interrupt data. The content length and parsing mode must strictly match the format defined for the report ID in the descriptor provided by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration.

**Type:** Uint8Array

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-InterruptData-data: Uint8Array--><!--Device-InterruptData-data: Uint8Array-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## id

```TypeScript
id: number
```

Report ID defined in the descriptor provided by [HidDeviceSdp](arkts-connectivity-hid-hiddevicesdp-i.md) during HID device registration, which is used to identify the report type. For a simple device without an ID, this parameter must be set to **0**. For a device that defines multiple report IDs, the corresponding ID value must be passed, which must be the same as the value defined in the descriptor.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-InterruptData-id: int--><!--Device-InterruptData-id: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
