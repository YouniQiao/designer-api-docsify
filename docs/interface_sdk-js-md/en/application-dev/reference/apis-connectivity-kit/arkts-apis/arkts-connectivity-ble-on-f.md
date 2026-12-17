# on

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## on('advertisingStateChange')

```TypeScript
function on(type: 'advertisingStateChange', callback: Callback<AdvertisingStateChangeInfo>): void
```

Subscribes to BLE advertising status. This API uses an asynchronous callback to return the result.

**Since:** 11

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-ble-function on(type: 'advertisingStateChange', callback: Callback<AdvertisingStateChangeInfo>): void--><!--Device-ble-function on(type: 'advertisingStateChange', callback: Callback<AdvertisingStateChangeInfo>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'advertisingStateChange' | Yes | Event type. The value **advertisingStateChange** indicates an advertising state change event. <br>This event is triggered if the advertising state changes when [ble.startAdvertising](arkts-connectivity-ble-startadvertising-f.md), [ble.stopAdvertising](arkts-connectivity-ble-stopadvertising-f.md), [ble.enableAdvertising](arkts-connectivity-ble-enableadvertising-f.md) or [ble.disableAdvertising](arkts-connectivity-ble-disableadvertising-f.md) is called. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AdvertisingStateChangeInfo](arkts-connectivity-ble-advertisingstatechangeinfo-i.md)&gt; | Yes | Callback used to return the advertising state change event. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { AsyncCallback, BusinessError } from '@kit.BasicServicesKit';
function onReceiveEvent(data: ble.AdvertisingStateChangeInfo) {
    console.info('bluetooth advertising state = ' + JSON.stringify(data));
}
try {
    ble.on('advertisingStateChange', onReceiveEvent);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```


## on('BLEDeviceFind')

```TypeScript
function on(type: 'BLEDeviceFind', callback: Callback<Array<ScanResult>>): void
```

Subscribes to BLE scan result reporting events. This API uses an asynchronous callback to return the result.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ble-function on(type: 'BLEDeviceFind', callback: Callback<Array<ScanResult>>): void--><!--Device-ble-function on(type: 'BLEDeviceFind', callback: Callback<Array<ScanResult>>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'BLEDeviceFind' | Yes | Event type. The value **BLEDeviceFind** indicates a scan result reporting event. <br>This event is triggered if a BLE device is discovered when [ble.startBLEScan](arkts-connectivity-ble-startblescan-f.md) is called. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;Array&lt;[ScanResult](arkts-connectivity-ble-scanresult-i.md)&gt;&gt; | Yes | Callback used to return the set of scan results. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { AsyncCallback, BusinessError } from '@kit.BasicServicesKit';
function onReceiveEvent(data: Array<ble.ScanResult>) {
    console.info('bluetooth device find = '+ JSON.stringify(data));
}
try {
    ble.on('BLEDeviceFind', onReceiveEvent);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
