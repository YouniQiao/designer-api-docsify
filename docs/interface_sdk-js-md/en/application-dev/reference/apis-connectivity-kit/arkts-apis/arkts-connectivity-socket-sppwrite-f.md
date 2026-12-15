# sppWrite

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppWrite

```TypeScript
function sppWrite(clientSocket: number, data: ArrayBuffer): void
```

Sends data to the peer end. This API can be used on both the client and server.

<br>- This API is valid only after the connection between the client and server is successfully established. <br>- To use this API on the client, make sure that a connection has been established successfully after [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. <br>- To use this API on the server, make sure that a connection has been established successfully after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) is called. <br>- If you need to detect errors such as abnormal disconnection during data transmission, you are advised to use [socket.sppWriteAsync](arkts-connectivity-socket-sppwriteasync-f.md). <br>- According to the Bluetooth protocol, the data channel needs to enter the sleep mode when it is idle to reduce power consumption. During the Bluetooth subsystem implementation, the data channel enters the sleep mode when no data is exchanged within 5s to 7s. As a result, it takes about 500 ms to exit the sleep mode before data is sent using this API. <br>- To reduce the time taken for the data channel to exit the sleep mode before data is sent, you are advised to send heartbeat data of any size to the data channel every 3s to keep the data channel alive. This prevents the data channel from entering the sleep mode, but increases the device power consumption.

<!--RP1--><!--RP1End-->

**Since:** 10

<!--Device-socket-function sppWrite(clientSocket: int, data: ArrayBuffer): void--><!--Device-socket-function sppWrite(clientSocket: int, data: ArrayBuffer): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| clientSocket | number | Yes | ID of the client socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) or [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. |
| data | ArrayBuffer | Yes | Data to write. <br>For an L2CAP link (**SPP_L2CAP** or **SPP_L2CAP_BLE**), the data size cannot exceed the maximum size of data that can be sent over the current link. You can obtain the maximum size by calling [socket.getMaxTransmitDataSize](arkts-connectivity-socket-getmaxtransmitdatasize-f.md). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2901054 | IO error. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let clientNumber = 1; // clientNumber is obtained by sppAccept or sppConnect.
let arrayBuffer = new ArrayBuffer(8);
let data = new Uint8Array(arrayBuffer);
data[0] = 123;
try {
    socket.sppWrite(clientNumber, arrayBuffer);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
