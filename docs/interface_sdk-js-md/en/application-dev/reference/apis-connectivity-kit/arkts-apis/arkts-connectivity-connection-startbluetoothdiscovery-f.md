# startBluetoothDiscovery

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## startBluetoothDiscovery

```TypeScript
function startBluetoothDiscovery(): void
```

Starts Bluetooth scanning to discover peer Bluetooth devices.

<br>- This API supports discovering both classic Bluetooth devices and Bluetooth Low Energy devices. The entire Bluetooth scanning process lasts about 12 seconds. <br>- The scan results can be obtained through the callback function of [connection.on('bluetoothDeviceFind')](arkts-connectivity-connection-on-f.md#onbluetoothdevicefind), supported since API version 10, or [connection.on('discoveryResult')](arkts-connectivity-connection-on-f.md#ondiscoveryresult), supported since API version 18. It is recommended to use [connection.on('discoveryResult')](arkts-connectivity-connection-on-f.md#ondiscoveryresult), which can obtain more device information. <br>- Do not call this API repeatedly during scanning. You can use [connection.isBluetoothDiscovering](arkts-connectivity-connection-isbluetoothdiscovering-f.md) to check whether Bluetooth is currently scanning. <br>- Calling [connection.stopBluetoothDiscovery](arkts-connectivity-connection-stopbluetoothdiscovery-f.md) stops the scanning process started by this API. Only after scanning stops can the next Bluetooth scan be started.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-connection-function startBluetoothDiscovery(): void--><!--Device-connection-function startBluetoothDiscovery(): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
function onReceiveEvent(data: Array<string>) {
    console.info('data length' + data.length);
}
try {
    connection.on('bluetoothDeviceFind', onReceiveEvent);
    connection.startBluetoothDiscovery();
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
