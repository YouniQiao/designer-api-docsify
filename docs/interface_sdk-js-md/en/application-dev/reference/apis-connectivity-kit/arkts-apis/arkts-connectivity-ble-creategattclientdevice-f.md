# createGattClientDevice

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## createGattClientDevice

```TypeScript
function createGattClientDevice(deviceId: string): GattClientDevice
```

Creates a [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) instance, which represents the client in a GATT connection.

<br>- This API supports only the BLE transport type. To customize the [BluetoothTransport](arkts-connectivity-connection-bluetoothtransport-e.md) type, use [createGattClientDevice](arkts-connectivity-ble-creategattclientdevice-f.md). <br>- You can use this instance to operate the client, for example, call [connect](arkts-connectivity-ble-gattserver-i.md#connect) to initiate a connection to the peer device and call [getServices](arkts-connectivity-ble-gattclientdevice-i.md#getservices-1) to obtain all service capabilities supported by the peer device. <br>- This API requires the device address of the server. You can obtain the device address of the server by calling [ble.startBLEScan](arkts-connectivity-ble-startblescan-f.md) or [startScan](arkts-connectivity-ble-blescanner-i.md#startscan) of [BleScanner](arkts-connectivity-ble-blescanner-i.md). Ensure that the BLE advertising of the server is enabled.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ble-function createGattClientDevice(deviceId: string): GattClientDevice--><!--Device-ble-function createGattClientDevice(deviceId: string): GattClientDevice-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | Address of the peer device, for example, XX:XX:XX:XX:XX:XX. |

**Return value:**

| Type | Description |
| --- | --- |
| [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) | **GattClientDevice** instance. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
try {
    let device: ble.GattClientDevice = ble.createGattClientDevice('XX:XX:XX:XX:XX:XX');
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```


## createGattClientDevice

```TypeScript
function createGattClientDevice(deviceId: string, setting: GattSetting): GattClientDevice
```

Creates a [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) instance, which represents the client in a GATT connection. You can use [GattSetting](arkts-connectivity-ble-gattsetting-i.md) to set GATT connection parameters.

<br>- You can use this instance to operate the client, for example, call [connect](arkts-connectivity-ble-gattserver-i.md#connect) to initiate a connection to the peer device and call [getServices](arkts-connectivity-ble-gattclientdevice-i.md#getservices-1) to obtain all service capabilities supported by the peer device. <br>- This API requires the device address of the server. You can obtain the device address of the server by calling [ble.startBLEScan](arkts-connectivity-ble-startblescan-f.md) or [startScan](arkts-connectivity-ble-blescanner-i.md#startscan) of [BleScanner](arkts-connectivity-ble-blescanner-i.md). Ensure that the BLE advertising of the server is enabled. <br>- When setting the transport type of the connection using [GattSetting](arkts-connectivity-ble-gattsetting-i.md), if the [BluetoothTransport](arkts-connectivity-connection-bluetoothtransport-e.md) type of the device is unknown, the default value is [TRANSPORT_LE](arkts-connectivity-connection-bluetoothtransport-e.md). However, the value cannot be set to [TRANSPORT_UNKNOWN](arkts-connectivity-connection-bluetoothtransport-e.md) (unknown device transport type). Otherwise, the [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) instance cannot be created. <br>- If automatic connection is supported when a remote device is available, that is, **autoConnect** is set to **true** for the **GattSetting** parameter, the [peer Bluetooth device address type](../../../connectivity/bluetooth/bluetooth-overview.md#bluetooth-device-address-type) must be a public address or static random address, or a resolvable private address obtained through [connection.pairDevice](arkts-connectivity-connection-pairdevice-f.md#pairdevice-1) pairing. A resolvable private address that is not paired does not support automatic connection when the remote device is available. The peer device cannot be connected by calling the **connect** method.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ble-function createGattClientDevice(deviceId: string, setting: GattSetting): GattClientDevice--><!--Device-ble-function createGattClientDevice(deviceId: string, setting: GattSetting): GattClientDevice-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | MAC address of the peer device, for example, XX:XX:XX:XX:XX:XX. |
| setting | [GattSetting](arkts-connectivity-ble-gattsetting-i.md) | Yes | GATT connection settings. |

**Return value:**

| Type | Description |
| --- | --- |
| [GattClientDevice](arkts-connectivity-ble-gattclientdevice-i.md) | **GattClientDevice** instance. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
import { connection } from '@kit.ConnectivityKit';
try {
    let setting: ble.GattSetting = {
        autoConnect: true,
        transport: connection.BluetoothTransport.TRANSPORT_LE
    };
    let device: ble.GattClientDevice = ble.createGattClientDevice('XX:XX:XX:XX:XX:XX', setting);
} catch (err) {
    console.error(`errCode: ${err.code}, errMessage: ${err.message}`);
}
```
