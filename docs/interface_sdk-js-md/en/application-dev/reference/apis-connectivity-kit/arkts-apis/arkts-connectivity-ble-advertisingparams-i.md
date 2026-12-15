# AdvertisingParams

```TypeScript
interface AdvertisingParams
```

Defines the parameters for initial BLE advertising.

According to the Bluetooth protocol, in extended advertising mode (that is, when [isExtended](arkts-connectivity-ble-advertisesetting-i.md) is set to **true**), the advertising parameter [connectable](arkts-connectivity-ble-advertisesetting-i.md) and the advertising response packet [advResponse](arkts-connectivity-ble-startadvertising-f.md) cannot coexist. That is, if [connectable](arkts-connectivity-ble-advertisesetting-i.md) is set to **true**, [advResponse](arkts-connectivity-ble-startadvertising-f.md) must be empty; if [connectable](arkts-connectivity-ble-advertisesetting-i.md) is set to **false**, [advResponse](arkts-connectivity-ble-startadvertising-f.md) cannot be empty.

**Since:** 11

<!--Device-ble-interface AdvertisingParams--><!--Device-ble-interface AdvertisingParams-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## advertisingData

```TypeScript
advertisingData: AdvertiseData
```

Advertising data.

**Type:** [AdvertiseData](arkts-connectivity-ble-advertisedata-i.md)

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingParams-advertisingData: AdvertiseData--><!--Device-AdvertisingParams-advertisingData: AdvertiseData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## advertisingResponse

```TypeScript
advertisingResponse?: AdvertiseData
```

Advertising response. If this parameter is not specified, the advertising response is not carried. In extended advertising mode (when **isExtended** is set to **true**), this parameter cannot coexist with **connectable**. When **connectable** is set to **true**, this parameter must be left empty. When **connectable** is set to **false**, this parameter cannot be left empty.

**Type:** [AdvertiseData](arkts-connectivity-ble-advertisedata-i.md)

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingParams-advertisingResponse?: AdvertiseData--><!--Device-AdvertisingParams-advertisingResponse?: AdvertiseData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## advertisingSettings

```TypeScript
advertisingSettings: AdvertiseSetting
```

Advertising settings.

**Type:** [AdvertiseSetting](arkts-connectivity-ble-advertisesetting-i.md)

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingParams-advertisingSettings: AdvertiseSetting--><!--Device-AdvertisingParams-advertisingSettings: AdvertiseSetting-End-->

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

<!--Device-AdvertisingParams-duration?: int--><!--Device-AdvertisingParams-duration?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
