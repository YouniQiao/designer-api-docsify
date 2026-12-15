# BatteryInfo (System API)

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

## deviceId

```TypeScript
deviceId: string
```

MAC address of the remote device.

**Type:** string

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BatteryInfo-deviceId: string--><!--Device-BatteryInfo-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
