# disableBluetooth

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## disableBluetooth

```TypeScript
function disableBluetooth(): void
```

Disables Bluetooth.

<br>- When this API is called, a dialog box is displayed, asking you whether to disable Bluetooth. If your application needs to detect the user's action in operating the Bluetooth switch dialog, you are advised to use [access.disableBluetoothAsync](arkts-connectivity-access-disablebluetoothasync-f.md). <br>- You can obtain the Bluetooth switch status through the [access.on('stateChange')](arkts-connectivity-access-on-f.md#onstatechange) callback. <br>- You are advised to call this API only when the Bluetooth switch status is [STATE_ON](arkts-connectivity-access-bluetoothstate-e.md). (You can call [access.getState](arkts-connectivity-access-getstate-f.md) to check the Bluetooth switch status.)

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-access-function disableBluetooth(): void--><!--Device-access-function disableBluetooth(): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
    access.disableBluetooth();
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
