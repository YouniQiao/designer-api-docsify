# getPersistentDeviceIds

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## getPersistentDeviceIds

```TypeScript
function getPersistentDeviceIds(): string[]
```

Obtains the persistently stored virtual MAC address of a Bluetooth device.

**Since:** 16

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth) and [ohos.permission.PERSISTENT_BLUETOOTH_PEERS_MAC](../../../security/AccessToken/restricted-permissions.md#ohospermissionpersistent_bluetooth_peers_mac)

**Atomic service API:** This API can be used in atomic services since API version 16.

<!--Device-access-function getPersistentDeviceIds(): string[]--><!--Device-access-function getPersistentDeviceIds(): string[]-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| string[] | List of persistently stored virtual MAC addresses. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Get persistent device address failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

try {
    let deviceIds = access.getPersistentDeviceIds();
} catch (err) {
    console.error('errCode: ' + err.code + ', errMessage: ' + err.message);
}
```
