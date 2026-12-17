# notifyDialogResult (System API)

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## notifyDialogResult

```TypeScript
function notifyDialogResult(notifyDialogResultParams: NotifyDialogResultParams): Promise<void>
```

Notifies the Bluetooth service of the user's action in operating the Bluetooth switch dialog. This API uses a promise to return the result.

<br>- Use this API with [access.enableBluetoothAsync](arkts-connectivity-access-enablebluetoothasync-f.md) (supported since API version 20). When an application requests to enable Bluetooth, call this API to notify the Bluetooth service of the user's action in operating the Bluetooth switch dialog. <br>- Use this API with [access.disableBluetoothAsync](arkts-connectivity-access-disablebluetoothasync-f.md) (supported since API version 20). When an application requests to disable Bluetooth, call this API to notify the Bluetooth service of the user's action in operating the Bluetooth switch dialog.

**Since:** 20

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth) and [ohos.permission.MANAGE_BLUETOOTH](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionmanage_bluetooth)

<!--Device-access-function notifyDialogResult(notifyDialogResultParams: NotifyDialogResultParams): Promise<void>--><!--Device-access-function notifyDialogResult(notifyDialogResultParams: NotifyDialogResultParams): Promise<void>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| notifyDialogResultParams | [NotifyDialogResultParams](arkts-connectivity-access-notifydialogresultparams-i-sys.md) | Yes | User's action in operating the Bluetooth switch dialog. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900099 | Operation failed. |

<!--Del-->
**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
    let notifyDialogResultParams: access.NotifyDialogResultParams = {
        "dialogType": 0,
        "dialogResult": true,
    };
    access.notifyDialogResult(notifyDialogResultParams);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```

<!--DelEnd-->
