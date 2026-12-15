# getL2capPsm

## Modules to Import

```TypeScript
import { socket } from '@kit.ConnectivityKit';
```

## getL2capPsm

```TypeScript
function getL2capPsm(serverSocket: number): number
```

Obtains the (Protocol/Service Multiplexer [PSM](../../../connectivity/bluetooth/terminology.md#psm)) value of the L2CAP socket on the server. The PSM value is used to identify a specific service data transmission channel.

> **NOTE:** 
> 
> This API must be called on the server after [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) is called, and the
> [SppType](arkts-connectivity-socket-spptype-e.md) passed to this API must be **SPP_L2CAP** or **SPP_L2CAP_BLE**.

**Since:** 20

<!--Device-socket-function getL2capPsm(serverSocket: int): int--><!--Device-socket-function getL2capPsm(serverSocket: int): int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| serverSocket | number | Yes | ID of the server socket. <br>You can obtain the value from the asynchronous callback returned after [socket.sppListen](arkts-connectivity-socket-spplisten-f.md) is called. |

**Return value:**

| Type | Description |
| --- | --- |
| number | PSM value of the L2CAP socket. <br>- If [SppType](arkts-connectivity-socket-spptype-e.md) is set to **SPP_L2CAP_BLE**, the valid value range of the return value is [0x01, 0xFF]. <br>- If [SppType](arkts-connectivity-socket-spptype-e.md) is set to **SPP_L2CAP**, the valid value range of the return value is [0x0000, 0xFFFF]. <br>- If the server connection fails to be established or [SppType](arkts-connectivity-socket-spptype-e.md) is not set to **L2CAP**, **-1** is returned. |

**Examples**

```TypeScript
import { BusinessError } from '@kit.BasicServicesKit';

// The server obtains the address of the client.
let serverNumber = 1; // Set serverNumber to the value of serverNumber returned by the sppListen callback.
try {
    let l2capPsm: number = socket.getL2capPsm(serverNumber);
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```
