# AdvertisingEnableParams

```TypeScript
interface AdvertisingEnableParams
```

Defines the parameters for enabling BLE advertising.

**Since:** 11

<!--Device-ble-interface AdvertisingEnableParams--><!--Device-ble-interface AdvertisingEnableParams-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## advertisingId

```TypeScript
advertisingId: number
```

Advertising ID. The value is assigned when [ble.startAdvertising](arkts-connectivity-ble-startadvertising-f.md) is called to start advertising for the first time.

**Type:** number

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingEnableParams-advertisingId: int--><!--Device-AdvertisingEnableParams-advertisingId: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## duration

```TypeScript
duration?: number
```

Advertising duration. The value range is [1, 65535], in 10 ms.

If this parameter is not specified or set to **0**, advertising packets are sent continuously.

**Type:** number

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingEnableParams-duration?: int--><!--Device-AdvertisingEnableParams-duration?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
