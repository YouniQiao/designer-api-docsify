# getRemoteDeviceSymbolName (System API)

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## getRemoteDeviceSymbolName

```TypeScript
function getRemoteDeviceSymbolName(deviceId: string): string
```

Obtains the icon name of the peer Bluetooth device.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function getRemoteDeviceSymbolName(deviceId: string): string--><!--Device-connection-function getRemoteDeviceSymbolName(deviceId: string): string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | Indicates the MAC address of the peer device. It consists of 12 hexadecimal characters and five colons(:), for example, 11:22:33:AA:BB:FF. |

**Return value:**

| Type | Description |
| --- | --- |
| string | Returns the symbol name of the peer device icon. If the peer device does not have the icon name, an empty character string is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| 2900003 | Bluetooth disabled. |
| [2900015](../errorcode-bluetoothManager.md#2900015-parameter-format-inconsistent-with-specifications) | The parameter format is incorrect or the value is out of range. |
| 2900099 | Operation failed. Possible causes: <br>1. The remote device is not found; <br>2. Internal system error, for example, IPC error. |
