# getVirtualAddressByHash

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## getVirtualAddressByHash

```TypeScript
function getVirtualAddressByHash(algorithmType: HashAlgorithmType, hashValue: string): string
```

Obtains the corresponding [virtual MAC address](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type) based on the hash value of the [actual MAC address](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type) of a paired device.

When [HashAlgorithmType](arkts-connectivity-connection-hashalgorithmtype-e.md) is HASH_ALGORITHM_SHA256, use the uppercase actual MAC address to generate the corresponding hash value (64 hexadecimal digits) through the SHA256 algorithm, take the last 32 digits as the input, and the letters in the hash value are case-insensitive.

**Since:** 24

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function getVirtualAddressByHash(algorithmType: HashAlgorithmType, hashValue: string): string--><!--Device-connection-function getVirtualAddressByHash(algorithmType: HashAlgorithmType, hashValue: string): string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| algorithmType | [HashAlgorithmType](arkts-connectivity-connection-hashalgorithmtype-e.md) | Yes | Hash algorithm type. |
| hashValue | string | Yes | Hash value, for example, "c10b57deb2e1aafd255596e0d4fd6789". |

**Return value:**

| Type | Description |
| --- | --- |
| string | Returns the virtual MAC address of the device corresponding to the hash value, for example, "XX:XX:XX:XX:XX:XX". The returned address is in uppercase. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900003 | Bluetooth disabled. |
| [2900015](../errorcode-bluetoothManager.md#2900015-parameter-format-inconsistent-with-specifications) | Parameter format mismatch with specification. |
| [2900016](../errorcode-bluetoothManager.md#2900016-device-not-paired) | Device unpaired. |
| 2900099 | Internal system error. For example, IPC error. Detailed error messages can be used to assist in locating the problem. |

**Examples**

```TypeScript
// If the actual address to be queried is 11:22:33:44:55:AA,
// the corresponding 64-digit hash value is d2204cb9b6d3d3962cc90fa54130efb4c10b57deb2e1aafd255596e0d4fd6789,
// Take the last 32 bits of the hash value when HashAlgorithmType is HASH_ALGORITHM_SHA256.
let hashValue: string = "c10b57deb2e1aafd255596e0d4fd6789";
try {
  let addr: string = connection.getVirtualAddressByHash(connection.HashAlgorithmType.HASH_ALGORITHM_SHA256, hashValue);
} catch (err) {
  console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
