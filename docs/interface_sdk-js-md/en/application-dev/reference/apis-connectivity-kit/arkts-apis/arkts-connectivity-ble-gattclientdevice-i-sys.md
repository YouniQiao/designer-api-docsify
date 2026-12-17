# GattClientDevice (System API)

```TypeScript
interface GattClientDevice
```

Represents a GATT client class. It provides APIs for connecting to and transmitting data with the server.

<br>- Before using the APIs of this class, you need to call [createGattClientDevice](arkts-connectivity-ble-creategattclientdevice-f.md) to construct a GATT client instance. <br>- You can create multiple instances of this class to manage multiple GATT connections.

**Since:** 10

<!--Device-ble-interface GattClientDevice--><!--Device-ble-interface GattClientDevice-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## writeCharacteristicValueWithContext

```TypeScript
writeCharacteristicValueWithContext(
      characteristic: BLECharacteristic, writeType: GattWriteType): Promise<GattRspContext>
```

Writes a value to the specified characteristic. This API uses a promise to return the result.

<br>- Unlike the [writeCharacteristicValue](arkts-connectivity-ble-gattclientdevice-i.md#writecharacteristicvalue-1) API, this API supports the function of returning responses from the server. After the characteristic value is written, the caller can obtain the timestamp and other information of the response message received by the local end from the server. <br>- This API supports only the write mode where writeType is set to [WRITE](arkts-connectivity-ble-gattwritetype-e.md) to obtain the response information from the server. <br>- You need to call [getServices](arkts-connectivity-ble-gattclientdevice-i.md#getservices-1) to obtain all capabilities supported by the server, and the specified input parameter characteristic value UUID must be included in these capabilities. Otherwise, the write operation fails. <br>- You can call the following APIs only after receiving an asynchronous callback: [readCharacteristicValue](arkts-connectivity-ble-gattclientdevice-i.md#readcharacteristicvalue-1),

[readDescriptorValue](arkts-connectivity-ble-gattclientdevice-i.md#readdescriptorvalue-1),

[writeCharacteristicValue](arkts-connectivity-ble-gattclientdevice-i.md#writecharacteristicvalue-1),

[writeDescriptorValue](arkts-connectivity-ble-gattclientdevice-i.md#writedescriptorvalue-1),

[setCharacteristicChangeNotification](arkts-connectivity-ble-gattclientdevice-i.md#setcharacteristicchangenotification-1), and [setCharacteristicChangeIndication](arkts-connectivity-ble-gattclientdevice-i.md#setcharacteristicchangeindication-1). <br>- The length of the characteristic data that can be written by an application at a time is limited to (MTU-3) bytes. The caller can specify the MTU size by calling [setBLEMtuSize](arkts-connectivity-ble-gattclientdevice-i.md#setblemtusize) as required to change the length of the characteristic data that can be written at a time.

**Since:** 23

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

**Model restriction:** This API can be used only in the stage model.

<!--Device-GattClientDevice-writeCharacteristicValueWithContext(      characteristic: BLECharacteristic, writeType: GattWriteType): Promise<GattRspContext>--><!--Device-GattClientDevice-writeCharacteristicValueWithContext(      characteristic: BLECharacteristic, writeType: GattWriteType): Promise<GattRspContext>-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| characteristic | [BLECharacteristic](arkts-connectivity-ble-blecharacteristic-i.md) | Yes | Characteristic to write. The length of data that can be written at a time is (MTU – 3) bytes, which can be adjusted by calling **setBLEMTUSize**. |
| writeType | [GattWriteType](arkts-connectivity-ble-gattwritetype-e.md) | Yes | Write type. Currently, only the **WRITE** type is supported. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[GattRspContext](arkts-connectivity-ble-gattrspcontext-i-sys.md)&gt; | Promise used to return the **GattRspContext** object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900011 | The operation is busy. The last operation is not complete. |
| 2900099 | Operation failed. |
| 2901001 | Write forbidden. |
| 2901003 | The connection is not established. |
| 2901004 | The connection is congested. |
| 2901005 | The connection is not encrypted. |
| 2901006 | The connection is not authenticated. |
| 2901007 | The connection is not authorized. |

<!--Del-->
**Examples**

```TypeScript
let descriptors: Array<ble.BLEDescriptor>  = [];
let bufferDesc = new ArrayBuffer(2);
let descV = new Uint8Array(bufferDesc);
descV[0] = 0; // Use the Client Characteristic Configuration descriptor as an example. When bit 0 and bit 1 are both set to 0, the notification and indication functions are disabled.
let descriptor: ble.BLEDescriptor = {serviceUuid: '00001810-0000-1000-8000-00805F9B34FB',
  characteristicUuid: '00001820-0000-1000-8000-00805F9B34FB',
  descriptorUuid: '00002902-0000-1000-8000-00805F9B34FB', descriptorValue: bufferDesc};
descriptors[0] = descriptor;

let bufferCCC = new ArrayBuffer(8);
let cccV = new Uint8Array(bufferCCC);
cccV[0] = 1;
let characteristic: ble.BLECharacteristic = {serviceUuid: '00001810-0000-1000-8000-00805F9B34FB',
  characteristicUuid: '00001820-0000-1000-8000-00805F9B34FB',
  characteristicValue: bufferCCC, descriptors:descriptors};
try {
    let device: ble.GattClientDevice = ble.createGattClientDevice('XX:XX:XX:XX:XX:XX');
    device.writeCharacteristicValueWithContext(characteristic, ble.GattWriteType.WRITE).then((rspContext: ble.GattRspContext) => {
        console.info('timestamp is: ' + rspContext.timestamp);
    });
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```

<!--DelEnd-->
