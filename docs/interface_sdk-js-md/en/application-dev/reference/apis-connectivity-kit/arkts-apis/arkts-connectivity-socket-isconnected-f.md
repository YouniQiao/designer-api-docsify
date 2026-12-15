# isConnected

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## isConnected

```TypeScript
function isConnected(clientSocket: number): boolean
```

Checks whether the current link is connected. This API can be used by both the client and server.

**Since:** 22

<!--Device-socket-function isConnected(clientSocket: int): boolean--><!--Device-socket-function isConnected(clientSocket: int): boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| clientSocket | number | Yes | ID of the client socket. <br>You can obtain the value from the asynchronous callback returned after [sppAccept](arkts-connectivity-socket-sppaccept-f.md) or [sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Whether the socket link is connected. The value **true** indicates that the socket link is connected, and **false** indicates the opposite. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

// clientNumber is obtained via sppAccept or sppConnect.
let clientSocket = 1; 
try {
    let result: boolean = socket.isConnected(clientSocket);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
