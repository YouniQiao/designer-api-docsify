# sppListen

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## sppListen

```TypeScript
function sppListen(name: string, options: SppOptions, callback: AsyncCallback<number>): void
```

Creates a server listening socket. This API uses an asynchronous callback to return the result.

<br>- To adapt to different use cases, you can create server sockets for different link types by setting the **type** parameter in [socket.SppOptions](arkts-connectivity-socket-sppoptions-i.md). This operation registers the corresponding service with the Bluetooth subsystem to indicate the capabilities supported by the server. <br>- The client can send a connection request to the server by calling [socket.sppConnect](arkts-connectivity-socket-sppconnect-f.md). <br>- If the server socket is no longer needed, the application needs to proactively close the socket by calling [socket.sppCloseServerSocket](arkts-connectivity-socket-sppcloseserversocket-f.md). The Bluetooth subsystem then deletes the corresponding service registered earlier. If the client initiates a connection at this time, the connection fails.

**Since:** 10

**Required permissions:** [ohos.permission.ACCESS_BLUETOOTH](../../../security/AccessToken/permissions-for-all-user.md#ohospermissionaccess_bluetooth)

<!--Device-socket-function sppListen(name: string, options: SppOptions, callback: AsyncCallback<int>): void--><!--Device-socket-function sppListen(name: string, options: SppOptions, callback: AsyncCallback<int>): void-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| name | string | Yes | Service name, which is a string of 0 to 256 characters. |
| options | [SppOptions](arkts-connectivity-socket-sppoptions-i.md) | Yes | Socket configuration parameters. |
| callback | [AsyncCallback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-asynccallback-i.md)&lt;number&gt; | Yes | Callback used to return the result. If the server socket is created successfully, **err** is **undefined**, and **data** is the ID (a non-negative number) of the server socket. Otherwise, **err** is an error object. |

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

let serverNumber = -1;
let serverSocket = (code: BusinessError, number: number) => {
  if (code) {
    console.error('sppListen error, code is ' + code);
    return;
  } else {
    serverNumber = number;
    console.info('sppListen success, serverNumber = ' + serverNumber);
  }
}

// Use the RFCOMM socket as an example.
let sppOption:socket.SppOptions = {uuid: '00001810-0000-1000-8000-00805F9B34FB', secure: false, type: socket.SppType.SPP_RFCOMM};
try {
    socket.sppListen('server1', sppOption, serverSocket);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
