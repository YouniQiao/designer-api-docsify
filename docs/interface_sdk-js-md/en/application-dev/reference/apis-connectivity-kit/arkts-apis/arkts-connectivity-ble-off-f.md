# off

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## off('advertisingStateChange')

```TypeScript
function off(type: 'advertisingStateChange', callback?: Callback<AdvertisingStateChangeInfo>): void
```

Unsubscribes from BLE advertising status. No BLE advertising state change events will be received when BLE advertising is stopped or started.

**Since:** 11

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-ble-function off(type: 'advertisingStateChange', callback?: Callback<AdvertisingStateChangeInfo>): void--><!--Device-ble-function off(type: 'advertisingStateChange', callback?: Callback<AdvertisingStateChangeInfo>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'advertisingStateChange' | Yes | Event type. The value **advertisingStateChange** indicates an advertising state change event. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[AdvertisingStateChangeInfo](arkts-connectivity-ble-advertisingstatechangeinfo-i.md)&gt; | No | Callback to unregister. <br>If this parameter is specified, it must be the same as the callback in [ble.on('advertisingStateChange')](arkts-connectivity-ble-on-f.md#onadvertisingstatechange). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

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
    ble.off('advertisingStateChange', onReceiveEvent);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```


## off('BLEDeviceFind')

```TypeScript
function off(type: 'BLEDeviceFind', callback?: Callback<Array<ScanResult>>): void
```

Unsubscribes from BLE scan result reporting events.

<br>- After [ble.stopBLEScan](arkts-connectivity-ble-stopblescan-f.md) is called to stop the BLE scan, call this API to unsubscribe from scan result reporting events if device discovery is no longer needed.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ble-function off(type: 'BLEDeviceFind', callback?: Callback<Array<ScanResult>>): void--><!--Device-ble-function off(type: 'BLEDeviceFind', callback?: Callback<Array<ScanResult>>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'BLEDeviceFind' | Yes | Event type. The value **BLEDeviceFind** indicates a scan result reporting event. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;Array&lt;[ScanResult](arkts-connectivity-ble-scanresult-i.md)&gt;&gt; | No | Callback to unregister. <br>If this parameter is specified, it must be the same as the callback in [ble.on('BLEDeviceFind')](arkts-connectivity-ble-on-f.md#onbledevicefind). If this parameter is not specified, all callbacks corresponding to the event type are unsubscribed. |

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
    ble.off('BLEDeviceFind', onReceiveEvent);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
