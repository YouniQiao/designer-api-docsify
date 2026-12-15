# AdvertisingDisableParams

```TypeScript
interface AdvertisingDisableParams
```

Defines the parameters for disabling BLE advertising.

**Since:** 11

<!--Device-ble-interface AdvertisingDisableParams--><!--Device-ble-interface AdvertisingDisableParams-End-->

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

<!--Device-AdvertisingDisableParams-advertisingId: int--><!--Device-AdvertisingDisableParams-advertisingId: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
