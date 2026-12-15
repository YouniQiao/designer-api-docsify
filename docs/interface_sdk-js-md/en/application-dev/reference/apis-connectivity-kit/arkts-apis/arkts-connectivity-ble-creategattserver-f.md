# createGattServer

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## createGattServer

```TypeScript
function createGattServer(): GattServer
```

Creates a [GattServer](arkts-connectivity-ble-gattserver-i.md) instance, which represents the server in a GATT connection.

<br>- You can use this instance to operate the server, for example, call [addService](arkts-connectivity-ble-gattserver-i.md#addservice) to add a server and use [notifyCharacteristicChanged](arkts-connectivity-ble-gattserver-i.md#notifycharacteristicchanged-1) report characteristic changes.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ble-function createGattServer(): GattServer--><!--Device-ble-function createGattServer(): GattServer-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**Return value:**

| Type | Description |
| --- | --- |
| [GattServer](arkts-connectivity-ble-gattserver-i.md) | **GattServer** instance created. |

**Examples**

```TypeScript
let gattServer: ble.GattServer = ble.createGattServer();
console.info('gatt success');
```
