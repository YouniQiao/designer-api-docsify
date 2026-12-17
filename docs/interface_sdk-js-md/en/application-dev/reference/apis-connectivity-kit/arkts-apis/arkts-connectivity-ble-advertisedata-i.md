# AdvertiseData

```TypeScript
interface AdvertiseData
```

Defines the BLE advertising packet data, which can also be used in the response to a scan request. Both traditional advertising and extended advertising are supported. The maximum length of a traditional advertising packet is 31 bytes, and the maximum length of an extended advertising packet is determined by the Bluetooth chip capability. The advertising will fail if the maximum length is exceeded.

<br>- In the traditional advertising mode, when all parameters are included (especially the advertising name, which is set by **includeDeviceName** or **advertiseName**), pay attention to the length of advertising packets.

**Since:** 10

<!--Device-ble-interface AdvertiseData--><!--Device-ble-interface AdvertiseData-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## advertiseName

```TypeScript
advertiseName?: string
```

Custom advertising name. If this parameter is not set, the custom advertising name is not carried by default.

This parameter cannot be used with **includeDeviceName**.

[ohos.permission.MANAGE_BLUETOOTH_ADVERTISER_NAME](../../../security/AccessToken/restricted-permissions.md#ohospermissionmanage_bluetooth_advertiser_name)

**Type:** string

**Since:** 23

**Required permissions:** [ohos.permission.MANAGE_BLUETOOTH_ADVERTISER_NAME](../../../security/AccessToken/restricted-permissions.md#ohospermissionmanage_bluetooth_advertiser_name)

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 23.

<!--Device-AdvertiseData-advertiseName?: string--><!--Device-AdvertiseData-advertiseName?: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## includeDeviceName

```TypeScript
includeDeviceName?: boolean
```

Whether to include the device name as the advertising name.

The value **true** means to include the Bluetooth device name, and the value **false** means the opposite. The default value is **false**.

If the application needs to customize an advertising name, **advertiseName** can be used. This parameter cannot be used with **advertiseName**.

**Type:** boolean

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseData-includeDeviceName?: boolean--><!--Device-AdvertiseData-includeDeviceName?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## includeTxPower

```TypeScript
includeTxPower?: boolean
```

Whether to include the transmit power.

The value **true** means to include the transmit power, and the value **false** means the opposite. The default value is **false**.

This parameter occupies three bytes.

**Type:** boolean

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-AdvertiseData-includeTxPower?: boolean--><!--Device-AdvertiseData-includeTxPower?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## manufactureData

```TypeScript
manufactureData: Array<ManufactureData>
```

Manufacturer data.

**Type:** Array&lt;[ManufactureData](arkts-connectivity-ble-manufacturedata-i.md)&gt;

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseData-manufactureData: Array<ManufactureData>--><!--Device-AdvertiseData-manufactureData: Array<ManufactureData>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## serviceData

```TypeScript
serviceData: Array<ServiceData>
```

Service data.

**Type:** Array&lt;[ServiceData](arkts-connectivity-ble-servicedata-i.md)&gt;

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseData-serviceData: Array<ServiceData>--><!--Device-AdvertiseData-serviceData: Array<ServiceData>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## serviceUuids

```TypeScript
serviceUuids: Array<string>
```

Service UUID.

**Type:** Array&lt;string&gt;

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-AdvertiseData-serviceUuids: Array<string>--><!--Device-AdvertiseData-serviceUuids: Array<string>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
