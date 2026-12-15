# GattRspContext (System API)

```TypeScript
interface GattRspContext
```

Information reported by the Bluetooth subsystem to the application after the client calls the [writeCharacteristicValueWithContext](arkts-connectivity-ble-gattclientdevice-i-sys.md#writecharacteristicvaluewithcontext) API and receives a response from the server.

**Since:** 23

<!--Device-ble-interface GattRspContext--><!--Device-ble-interface GattRspContext-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## timestamp

```TypeScript
timestamp: number
```

Time when the local end receives the GATT response message from the peer end, in the UNIX timestamp format. The value is in microseconds.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-GattRspContext-timestamp: long--><!--Device-GattRspContext-timestamp: long-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
