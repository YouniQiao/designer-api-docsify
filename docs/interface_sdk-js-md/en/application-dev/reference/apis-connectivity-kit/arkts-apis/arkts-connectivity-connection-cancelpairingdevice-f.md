# cancelPairingDevice

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## cancelPairingDevice

```TypeScript
function cancelPairingDevice(deviceId: string, callback: AsyncCallback<void>): void
```

Cancels the pairing of a device. Unlike **cancelPairedDevice** which is used to delete a paired device, this API is used to cancel an ongoing pairing process. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function cancelPairingDevice(deviceId: string, callback: AsyncCallback<void>): void--><!--Device-connection-function cancelPairingDevice(deviceId: string, callback: AsyncCallback<void>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the remote device to cancel, consisting of 12 hexadecimal characters and 5 colons (:), for example, XX:XX:XX:XX:XX:XX. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;void&gt; | Yes | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| [2900018](../errorcode-bluetoothManager.md#2900018-pairing-initiated-by-another-application) | The pairing is initiated by another application and cannot be cancelled.<br>**Applicable version:** 26.1.0 and later |
| [2900019](../errorcode-bluetoothManager.md#2900019-device-not-in-pairing-state) | The device is not in the pairing state.<br>**Applicable version:** 26.1.0 and later |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
    connection.cancelPairingDevice('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```


## cancelPairingDevice

```TypeScript
function cancelPairingDevice(deviceId: string): Promise<void>
```

Cancels the pairing of a device. Unlike **cancelPairedDevice** which is used to delete a paired device, this API is used to cancel an ongoing pairing process. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function cancelPairingDevice(deviceId: string): Promise<void>--><!--Device-connection-function cancelPairingDevice(deviceId: string): Promise<void>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the remote device to cancel, consisting of 12 hexadecimal characters and 5 colons (:), for example, XX:XX:XX:XX:XX:XX. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| [2900018](../errorcode-bluetoothManager.md#2900018-pairing-initiated-by-another-application) | The pairing is initiated by another application and cannot be cancelled.<br>**Applicable version:** 26.1.0 and later |
| [2900019](../errorcode-bluetoothManager.md#2900019-device-not-in-pairing-state) | The device is not in the pairing state.<br>**Applicable version:** 26.1.0 and later |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
    connection.cancelPairingDevice('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
