# deletePersistentDeviceId

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## deletePersistentDeviceId

```TypeScript
function deletePersistentDeviceId(deviceId: string): Promise<void>
```

Deletes the persistently stored virtual MAC address of a Bluetooth device. This API uses a promise to return the result.

<br>- The virtual MAC address is persistently stored through [access.addPersistentDeviceId](arkts-connectivity-access-addpersistentdeviceid-f.md).

**Since:** 16

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth) and [ohos.permission.PERSISTENT_BLUETOOTH_PEERS_MAC](../../../security/AccessToken/restricted-permissions.md#ohospermissionpersistent_bluetooth_peers_mac)

**Atomic service API:** This API can be used in atomic services since API version 16.

<!--Device-access-function deletePersistentDeviceId(deviceId: string): Promise<void>--><!--Device-access-function deletePersistentDeviceId(deviceId: string): Promise<void>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | Virtual MAC address of the peer device, for example, XX:XX:XX:XX:XX:XX. <br>This address is typically obtained from Bluetooth scan results, which can be retrieved, for example, by calling [startScan](arkts-connectivity-ble-blescanner-i.md#startscan) or [connection.startBluetoothDiscovery](arkts-connectivity-connection-startbluetoothdiscovery-f.md). |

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
| 2900003 | Bluetooth disabled. |
| 2900099 | delete persistent device address failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let deviceId = '11:22:33:44:55:66' // The address can be obtained through BLE scanning.
try {
    access.deletePersistentDeviceId(deviceId);
} catch (err) {
    console.error('errCode: ' + err.code + ', errMessage: ' + err.message);
}
```
