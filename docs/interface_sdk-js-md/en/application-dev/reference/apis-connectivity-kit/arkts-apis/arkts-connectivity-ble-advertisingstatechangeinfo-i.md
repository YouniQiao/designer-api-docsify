# AdvertisingStateChangeInfo

```TypeScript
interface AdvertisingStateChangeInfo
```

Defines the BLE advertising status information.

**Since:** 11

<!--Device-ble-interface AdvertisingStateChangeInfo--><!--Device-ble-interface AdvertisingStateChangeInfo-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## advertisingId

```TypeScript
advertisingId: number
```

Advertising ID. It is assigned in initial advertising and is used to identify subsequent advertising operations.

**Type:** number

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingStateChangeInfo-advertisingId: int--><!--Device-AdvertisingStateChangeInfo-advertisingId: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## state

```TypeScript
state: AdvertisingState
```

BLE advertising status.

**Type:** [AdvertisingState](arkts-connectivity-ble-advertisingstate-e.md)

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingStateChangeInfo-state: AdvertisingState--><!--Device-AdvertisingStateChangeInfo-state: AdvertisingState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
