# setLocalName

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## setLocalName

```TypeScript
function setLocalName(name: string): void
```

Sets the name of the local Bluetooth device. The name cannot be an empty string; otherwise, the operation fails.

> **NOTE:** 

> This API is supported since API version 10 and deprecated since API version 12 for security and sensitive
> information concerns. No substitute is provided. To change the Bluetooth device name of the local device, you can
> do so in the system settings.

**Since:** 10

**Deprecated since:** 12

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function setLocalName(name: string): void--><!--Device-connection-function setLocalName(name: string): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| name | string | Yes | Bluetooth name to set. The name length ranges from (0, 248], in bytes. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission denied. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Invalid parameter. Possible causes: 1. Mandatory parameters are left unspecified. <br>2. Incorrect parameter types. 3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
try {
    connection.setLocalName('device_name');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
