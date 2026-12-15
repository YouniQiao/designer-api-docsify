# sppAccept

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppAccept

```TypeScript
function sppAccept(serverSocket: number, callback: AsyncCallback<number>): void
```

Accepts the socket connection request from the client. This API uses an asynchronous callback to return the result.

<br>- This API can be called to listen for the client connection request only after the server socket is created by calling [socket.sppListen](arkts-connectivity-socket-spplisten-f.md). <br>- This API is in blocking mode until a connection request is received from the client. <br>- The client can send a connection request to the server by calling [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md). <br>- After the connection is established, the server can send data to the client by calling APIs such as [socket.sppWrite](arkts-connectivity-socket-sppwrite-f.md), [socket.sppWriteAsync](arkts-connectivity-socket-sppwriteasync-f.md) and [socket.sppReadAsync](arkts-connectivity-socket-sppreadasync-f.md). <br>- If the connection is no longer needed, the server can call [socket.sppCloseClientSocket](arkts-connectivity-socket-sppcloseclientsocket-f.md) to disconnect the specified client socket.

**Since:** 10

<!--Device-socket-function sppAccept(serverSocket: int, callback: AsyncCallback<int>): void--><!--Device-socket-function sppAccept(serverSocket: int, callback: AsyncCallback<int>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| serverSocket | number | Yes | ID of the server socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) is called. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;number&gt; | Yes | Callback used to return the result. If the connection is established successfully, **err** is **undefined**, and **data** is the ID (a non-negative number) of the client socket that initiates the connection request. Otherwise, **err** is an error object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let clientNumber = -1;
let serverNumber = 1;
let acceptClientSocket = (code: BusinessError, number: number) => {
  if (code) {
    console.error('sppListen error, code is ' + code);
    return;
  } else {
    clientNumber = number; // The obtained clientNumber is used as the socket ID for subsequent read/write operations on the client.
    console.info('sppListen success, clientNumber = ' + clientNumber);
  }
}
try {
    socket.sppAccept(serverNumber, acceptClientSocket); // serverNumber is the server number returned by the sppListen callback.
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
