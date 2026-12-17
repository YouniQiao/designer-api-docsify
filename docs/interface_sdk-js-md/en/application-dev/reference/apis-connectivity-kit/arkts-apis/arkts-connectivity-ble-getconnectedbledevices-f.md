# getConnectedBLEDevices

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## getConnectedBLEDevices

```TypeScript
function getConnectedBLEDevices(): Array<string>
```

Obtains the BLE devices that have been connected to the local device via GATT.

<br>- It is recommended that this API be used on the server. If this API is used on the client, the returned device address is empty.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-ble-function getConnectedBLEDevices(): Array<string>--><!--Device-ble-function getConnectedBLEDevices(): Array<string>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;string&gt; | Addresses of BLE devices that have been connected to the local device via GATT. <br>For security purposes, the device addresses obtained are virtual MAC addresses. <br>- The virtual address remains unchanged after a device is paired successfully. <br>- If Bluetooth is disabled and then enabled again, the virtual address will change immediately. <br>- If the pairing is canceled, the Bluetooth subsystem will determine when to change the address based on the actual usage of the address. If the address is being used by another application, the address will not change immediately. <br>- To persistently save the addresses, call [access.addPersistentDeviceId](arkts-connectivity-access-addpersistentdeviceid-f.md). |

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
try {
    let result: Array<string> = ble.getConnectedBLEDevices();
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```


## getConnectedBLEDevices

```TypeScript
function getConnectedBLEDevices(profile: BleProfile): Array<string>
```

Obtains the BLE devices that have been connected to the local device via GATT according to the specified profile type.

<br>- If the local device is specified as the client, the addresses of all servers that are connected to the local device are returned. <br>- If the local device is specified as the server, the addresses of all clients that are connected to the local device are returned. <br>- If the local device is specified as both the client and server, the addresses of all clients and servers that are connected to the local device are returned.

**Since:** 21

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-ble-function getConnectedBLEDevices(profile: BleProfile): Array<string>--><!--Device-ble-function getConnectedBLEDevices(profile: BleProfile): Array<string>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| profile | [BleProfile](arkts-connectivity-ble-bleprofile-e.md) | Yes | Profile type of the local device, which indicates the communication role of the device in the GATT link. <br>- GATT_CLIENT indicates that the local device is specified as the client, and all peer devices that are connected to the local device via GATT are servers. |

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;string&gt; | Addresses of BLE devices that have been connected to the local device via GATT. <br>For security purposes, the device addresses obtained are virtual MAC addresses. <br>- The virtual address remains unchanged after a device is paired successfully. <br>- If a device is unpaired or Bluetooth is disabled, the virtual address will change after the device is paired again. The Bluetooth subsystem will determine when to change the address based on the actual usage of the address. If the address is being used by another application, the address will not change immediately. <br>- To persistently save the addresses, call [access.addPersistentDeviceId](arkts-connectivity-access-addpersistentdeviceid-f.md). |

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
try {
    let result: Array<string> = ble.getConnectedBLEDevices(ble.BleProfile.GATT_CLIENT);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
