# BatteryInfo (System API)

```TypeScript
interface BatteryInfo
```

Describes the battery information of a device.

**Since:** 26.0.0

<!--Device-bas-interface BatteryInfo--><!--Device-bas-interface BatteryInfo-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { bas } from '@kit.ConnectivityKit';
```

## batteryLevel

```TypeScript
batteryLevel: number
```

Battery level. The value range is [–1, 100], in percentage. The value **–1** indicates that there is no battery level information.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-batteryLevel: int--><!--Device-BatteryInfo-batteryLevel: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## deviceId

```TypeScript
deviceId: BluetoothAddress
```

Address of the peer device.

**Type:** [BluetoothAddress](arkts-connectivity-common-bluetoothaddress-i.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-deviceId: BluetoothAddress--><!--Device-BatteryInfo-deviceId: BluetoothAddress-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
