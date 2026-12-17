# off

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## off('stateChange')

```TypeScript
function off(type: 'stateChange', callback?: Callback<BluetoothState>): void
```

Disables listening for Bluetooth status change events of the local device. Since API version 18, the **ohos.permission.ACCESS_BLUETOOTH** permission is no longer verified.

**Since:** 10

**Required permissions:** 
- API version 18 and later: N/A
- API versions 10 to 17: [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-access-function off(type: 'stateChange', callback?: Callback<BluetoothState>): void--><!--Device-access-function off(type: 'stateChange', callback?: Callback<BluetoothState>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'stateChange' | Yes | Event type. The value **stateChange** indicates a Bluetooth status change event. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[BluetoothState](arkts-connectivity-access-bluetoothstate-e.md)&gt; | No | Callback to unregister. <br>If this parameter is specified, it must be the same as the callback in [access.on('stateChange')](arkts-connectivity-access-on-f.md#onstatechange). If this parameter is not specified, all callbacks corresponding to the event type are unregistered. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API.<br>**Applicable version:** 10 - 17 |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

function onReceiveEvent(data: access.BluetoothState) {
    console.info('bluetooth state = '+ JSON.stringify(data));
}
try {
    access.on('stateChange', onReceiveEvent);
    access.off('stateChange', onReceiveEvent);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
