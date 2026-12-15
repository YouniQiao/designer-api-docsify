# AdvertiseSetting

```TypeScript
interface AdvertiseSetting
```

Defines the BLE advertising parameters.

**Since:** 10

<!--Device-ble-interface AdvertiseSetting--><!--Device-ble-interface AdvertiseSetting-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## connectable

```TypeScript
connectable?: boolean
```

Whether the advertising is connectable. The value **true** indicates that the advertising is connectable, and the value false indicates the opposite. The default value is **true**.

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseSetting-connectable?: boolean--><!--Device-AdvertiseSetting-connectable?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## interval

```TypeScript
interval?: number
```

Advertising interval.

The value range is [32, 16777215], in slots. One slot represents 0.625 ms. The default value is **1600**.

The maximum value is **16384** for traditional advertising.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseSetting-interval?: int--><!--Device-AdvertiseSetting-interval?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## isExtended

```TypeScript
isExtended?: boolean
```

Whether to use extended advertising. The value **false** indicates that the traditional advertising is used, and the maximum packet length is 31 bytes. The value **true** indicates that the extended advertising is used, and the maximum packet length is determined by the Bluetooth chip capability. false

**Type:** boolean

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-AdvertiseSetting-isExtended?: boolean--><!--Device-AdvertiseSetting-isExtended?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## txPower

```TypeScript
txPower?: number
```

Transmit power. The value range is [–127, 1], in dBm. The default value is **–7**.

Considering performance and power consumption, the recommended parameter values are as follows: **1** for high level, **-7** for medium level, and **-15** for low level.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseSetting-txPower?: int--><!--Device-AdvertiseSetting-txPower?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
