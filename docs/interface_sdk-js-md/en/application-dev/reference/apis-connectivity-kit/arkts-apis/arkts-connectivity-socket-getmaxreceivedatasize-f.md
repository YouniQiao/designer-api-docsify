# getMaxReceiveDataSize

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## getMaxReceiveDataSize

```TypeScript
function getMaxReceiveDataSize(clientSocket: number): number
```

Obtains the maximum size of data that can be received on the current socket link type. This API can be used by both the client and server. When data is received through [socket.sppReadAsync](arkts-connectivity-socket-sppreadasync-f.md) or [socket.on('sppRead')](arkts-connectivity-socket-on-f.md#onsppread), the size of data received at a time cannot exceed the return value of this API. This limitation does not apply to the **SPP_RFCOMM** link type. For example, when a large amount of data needs to be received, such as file transfer and data synchronization, you can call this API to obtain the maximum amount of data that can be received at a time, so that the received data can be fragmented.

<br>- To use this API on the client, make sure that a connection has been established successfully after [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. <br>- To use this API on the server, make sure that a connection has been established successfully after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) is called. <br>- The return value is **0** if the socket link type is [SPP_RFCOMM](arkts-connectivity-socket-spptype-e.md), indicating that the maximum size of received data is unlimited.

**Since:** 22

<!--Device-socket-function getMaxReceiveDataSize(clientSocket: int): int--><!--Device-socket-function getMaxReceiveDataSize(clientSocket: int): int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| clientSocket | number | Yes | ID of the client socket. <br>You can obtain the value from the asynchronous callback returned after [sppAccept](arkts-connectivity-socket-sppaccept-f.md) or [sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. |

**Return value:**

| Type | Description |
| --- | --- |
| number | Maximum size of the received data, in bytes. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

// clientNumber is obtained via sppAccept or sppConnect.
let clientSocket = 1; 
try {
    let result: number = socket.getMaxReceiveDataSize(clientSocket);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
