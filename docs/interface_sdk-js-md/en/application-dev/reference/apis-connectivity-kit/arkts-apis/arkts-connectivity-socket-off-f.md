# off

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## off('sppRead')

```TypeScript
function off(type: 'sppRead', clientSocket: number, callback?: Callback<ArrayBuffer>): void
```

Unsubscribes from socket read request events.

<br>- This API can be called to cancel the subscription only after [socket.on('sppRead')](arkts-connectivity-socket-on-f.md#onsppread) is successfully called. <br>- To use this API on the client, make sure that a connection has been established successfully after [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. <br>- To use this API on the server, make sure that a connection has been established successfully after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) is called.

**Since:** 10

<!--Device-socket-function off(type: 'sppRead', clientSocket: number, callback?: Callback<ArrayBuffer>): void--><!--Device-socket-function off(type: 'sppRead', clientSocket: number, callback?: Callback<ArrayBuffer>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | 'sppRead' | Yes | Event type. The value **sppRead** indicates the SPP read request event. |
| clientSocket | number | Yes | ID of the client socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppAccept](arkts-connectivity-socket-sppaccept-f.md) or [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md) is called. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;ArrayBuffer&gt; | No | Callback to unregister. <br>If this parameter is specified, it must be the same as the callback in [socket.on('sppRead')](arkts-connectivity-socket-on-f.md#onsppread). If this parameter is not specified, all callbacks corresponding to the event type are unregistered. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let clientNumber = 1; // clientNumber is obtained by sppAccept or sppConnect.
try {
    socket.off('sppRead', clientNumber);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
