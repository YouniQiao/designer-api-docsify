# sppConnect

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppConnect

```TypeScript
function sppConnect(deviceId: string, options: SppOptions, callback: AsyncCallback<number>): void
```

Creates a client socket and sends a connection request to the specific service of the server. This API uses an asynchronous callback to return the result.

<br>- The **type** parameter in [SppOptions](arkts-connectivity-socket-sppoptions-i.md) indicates the type of the service to be connected. <br>- Ensure that the service to be connected is available on the server. The server can use [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) to subscribe to connection requests from the client. <br>- After the connection is established, the client can call [socket.sppWrite](arkts-connectivity-socket-sppwrite-f.md) or [socket.sppWriteAsync](arkts-connectivity-socket-sppwriteasync-f.md) to transmit data with the server. <br>- If the connection is no longer needed, the client can call [socket.sppCloseClientSocket](arkts-connectivity-socket-sppcloseclientsocket-f.md) to disconnect the connection.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

<!--Device-socket-function sppConnect(deviceId: string, options: SppOptions, callback: AsyncCallback<int>): void--><!--Device-socket-function sppConnect(deviceId: string, options: SppOptions, callback: AsyncCallback<int>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| deviceId | string | Yes | Address of the remote device, for example, XX:XX:XX:XX:XX:XX. |
| options | [SppOptions](arkts-connectivity-socket-sppoptions-i.md) | Yes | Socket configuration parameters. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;number&gt; | Yes | Callback used to return the result. If the connection is successfully initiated by the client, **err** is **undefined**, and **data** is the ID (a non-negative number) of the current client socket. Otherwise, **err** is an error object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | [Sync] Parameter error. Possible causes: <br>1. Mandatory parameters are left unspecified; <br>2. Incorrect parameter types; <br>3. Parameter verification failed. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability; <br>2. The chip does not support the capability; <br>3. A dependent service feature is not supported. |
| 2900001 | Service stopped. |
| 2900003 | Bluetooth disabled. |
| 2900004 | Profile not supported. |
| 2900099 | Operation failed. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

let clientSocket = (code: BusinessError, number: number) => {
  if (code) {
    console.error('sppConnect error, code is ' + code);
    return;
  } else {
    // The obtained number is used as the socket ID for subsequent read/write operations on the client.
    console.info('bluetooth clientSocket Number: ' + number);
  }
}

// Use the RFCOMM socket as an example.
let sppOption:socket.SppOptions = {uuid: '00001810-0000-1000-8000-00805F9B34FB', secure: false, type: socket.SppType.SPP_RFCOMM};
try {
    socket.sppConnect('XX:XX:XX:XX:XX:XX', sppOption, clientSocket);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
