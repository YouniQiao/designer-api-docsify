# getRemoteDeviceBatteryInfo (System API)

## Modules to Import

```TypeScript
import { bas } from '@kit.ConnectivityKit';
```

## getRemoteDeviceBatteryInfo

```TypeScript
function getRemoteDeviceBatteryInfo(deviceId: BluetoothAddress): Promise<BatteryInfo>
```

Queries the battery level of a peer device. This API uses a promise to return the result.

<br>- Before using this API, you are advised to use [isBasSupported](arkts-connectivity-bas-isbassupported-f-sys.md) to check whether the local device supports obtaining the battery level of a peer device. <br>- Only BLE peripheral devices that support the battery service (with UUID of **0000180F-0000-1000-8000-00805F9B34FB**) defined by the Bluetooth protocol can obtain the battery level. <br>- You can obtain the battery level of the peer Bluetooth device from the callback of [onBatteryChange](arkts-connectivity-bas-onbatterychange-f-sys.md). <br>- This API can be used to obtain the battery level of the peer Bluetooth device based on the actual and random MAC addresses of the peer device.

**Since:** 26.0.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-bas-function getRemoteDeviceBatteryInfo(deviceId: BluetoothAddress): Promise<BatteryInfo>--><!--Device-bas-function getRemoteDeviceBatteryInfo(deviceId: BluetoothAddress): Promise<BatteryInfo>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | [BluetoothAddress](arkts-connectivity-common-bluetoothaddress-i.md) | Yes | Address of the peer device. <br>- **address**, **addressType**, and **rawAddressType** in **BluetoothAddress** are mandatory. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[BatteryInfo](arkts-connectivity-connection-batteryinfo-i.md)&gt; | Promise used to return the battery level of the peer device. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Remote Device profile not supported. |
| 2900099 | Operation failed. |
| 2901003 | Connection not established. |
