# addPersistentDeviceId

## Modules to Import

```TypeScript
import { access } from '@kit.ConnectivityKit';
```

## addPersistentDeviceId

```TypeScript
function addPersistentDeviceId(deviceId: string): Promise<void>
```

Stores the virtual MAC address of a Bluetooth device persistently. This API uses a promise to return the result.

<br>- The device address (virtual MAC address) obtained through Bluetooth APIs, such as the scan API, is different from the actual device MAC address. The Bluetooth subsystem stores the mapping between the virtual MAC address and the actual device MAC address. If the application wants to perform operations on the Bluetooth device for a long time, you are advised to use this API to store the virtual MAC address of the device persistently. The address mapping will not change. <br>- The virtual MAC address to be stored persistently must be valid. You can use [access.isValidRandomDeviceId](arkts-connectivity-access-isvalidrandomdeviceid-f.md) to check whether its validity. <br>- When using this API, ensure that the real address of the peer Bluetooth device corresponding to the virtual MAC address remains unchanged. If the real address of the peer device changes, the persistently stored address will become invalid and unusable. If the app is uninstalled and reinstalled, the persistent storage will become invalid and the app needs to be added again. <br>- You can call [access.deletePersistentDeviceId](arkts-connectivity-access-deletepersistentdeviceid-f.md) to delete the persistently stored virtual MAC address.

**Since:** 16

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth) and [ohos.permission.PERSISTENT_BLUETOOTH_PEERS_MAC](../../../security/AccessToken/restricted-permissions.md#ohospermissionpersistent_bluetooth_peers_mac)

**Atomic service API:** This API can be used in atomic services since API version 16.

<!--Device-access-function addPersistentDeviceId(deviceId: string): Promise<void>--><!--Device-access-function addPersistentDeviceId(deviceId: string): Promise<void>-End-->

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
| 2900010 | The number of supported device addresses has reached the upper limit. |
| 2900099 | Add persistent device address failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let deviceId = '11:22:33:44:55:66' // The address can be obtained through BLE scanning.
try {
    access.addPersistentDeviceId(deviceId);
} catch (err) {
    console.error('errCode: ' + err.code + ', errMessage: ' + err.message);
}
```
