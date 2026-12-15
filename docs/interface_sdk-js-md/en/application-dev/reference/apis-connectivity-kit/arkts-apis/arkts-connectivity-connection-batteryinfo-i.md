# BatteryInfo

```TypeScript
interface BatteryInfo
```

Describes the battery level of a device.

Only devices that support the specific **Attention** (AT) command (including +XEVENT and IPHONEACCEV) can report valid battery level information.

**Since:** 12

<!--Device-connection-interface BatteryInfo--><!--Device-connection-interface BatteryInfo-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## batteryLevel

```TypeScript
batteryLevel: number
```

Battery level of the device. The value range is [0, 100], in percentage (%). If the value is **-1**, no battery level is available.

**Type:** number

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-batteryLevel: int--><!--Device-BatteryInfo-batteryLevel: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## boxBatteryLevel

```TypeScript
boxBatteryLevel: number
```

Battery level of the earbud compartment if the device is a Bluetooth earbud. The value range is [0, 100], in percentage (%). If the value is **-1**, no battery level is available.

**Type:** number

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-boxBatteryLevel: int--><!--Device-BatteryInfo-boxBatteryLevel: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## boxChargeState

```TypeScript
boxChargeState: DeviceChargeState
```

Charging status of the earbud compartment if the device is a Bluetooth earbud.

**Type:** [DeviceChargeState](arkts-connectivity-connection-devicechargestate-e.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-boxChargeState: DeviceChargeState--><!--Device-BatteryInfo-boxChargeState: DeviceChargeState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## leftEarBatteryLevel

```TypeScript
leftEarBatteryLevel: number
```

Battery level of the left earbud if the device is a Bluetooth earbud. The value range is [0, 100], in percentage (%). If the value is **-1**, no battery level is available.

**Type:** number

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-leftEarBatteryLevel: int--><!--Device-BatteryInfo-leftEarBatteryLevel: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## leftEarChargeState

```TypeScript
leftEarChargeState: DeviceChargeState
```

Charging status of the left earbud if the device is a Bluetooth earbud.

**Type:** [DeviceChargeState](arkts-connectivity-connection-devicechargestate-e.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-leftEarChargeState: DeviceChargeState--><!--Device-BatteryInfo-leftEarChargeState: DeviceChargeState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## rightEarBatteryLevel

```TypeScript
rightEarBatteryLevel: number
```

Battery level of the right earbud if the device is a Bluetooth earbud. The value range is [0, 100], in percentage (%). If the value is **-1**, no battery level is available.

**Type:** number

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-rightEarBatteryLevel: int--><!--Device-BatteryInfo-rightEarBatteryLevel: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## rightEarChargeState

```TypeScript
rightEarChargeState: DeviceChargeState
```

Charging status of the right earbud if the device is a Bluetooth earbud.

**Type:** [DeviceChargeState](arkts-connectivity-connection-devicechargestate-e.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-rightEarChargeState: DeviceChargeState--><!--Device-BatteryInfo-rightEarChargeState: DeviceChargeState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
