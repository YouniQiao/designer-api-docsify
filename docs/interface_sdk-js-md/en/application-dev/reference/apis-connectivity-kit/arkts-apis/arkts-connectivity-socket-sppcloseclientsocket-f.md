# sppCloseClientSocket

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppCloseClientSocket

```TypeScript
function sppCloseClientSocket(socket: number): void
```

Closes the specified client socket and disconnects the client from the server. This API can be used on both the client and server.

<br>- To use this API on the client, make sure that a connection has been established successfully after [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. <br>- To use this API on the server, make sure that a connection has been established successfully after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) is called. <br>- If a socket connection is no longer needed, the application must disconnect the connection between the client and server by calling this API.

**Since:** 10

<!--Device-socket-function sppCloseClientSocket(socket: int): void--><!--Device-socket-function sppCloseClientSocket(socket: int): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socket | number | Yes | ID of the client socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) or [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let clientNumber = 1; // clientNumber is obtained by sppAccept or sppConnect.
try {
    socket.sppCloseClientSocket(clientNumber);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
