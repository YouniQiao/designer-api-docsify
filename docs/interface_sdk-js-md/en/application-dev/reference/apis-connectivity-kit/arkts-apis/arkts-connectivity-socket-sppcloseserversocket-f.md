# sppCloseServerSocket

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppCloseServerSocket

```TypeScript
function sppCloseServerSocket(socket: number): void
```

Deletes the specified server socket. This API can only be used on the server.

<br>- You need to call [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) first to obtain the valid ID of the server socket. <br>- If listening is no longer required for the server socket, you can call this API to close the socket. The Bluetooth subsystem then deletes the corresponding service registered earlier. If the client initiates a connection at this time, the connection fails. <br>- If the server socket is connected to other clients, the connection will be disconnected after this API is called.

**Since:** 10

<!--Device-socket-function sppCloseServerSocket(socket: int): void--><!--Device-socket-function sppCloseServerSocket(socket: int): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socket | number | Yes | ID of the server socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) is called. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let serverNumber = 1; // Set serverNumber to the value of serverNumber returned by the sppListen callback.
try {
    socket.sppCloseServerSocket(serverNumber);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
