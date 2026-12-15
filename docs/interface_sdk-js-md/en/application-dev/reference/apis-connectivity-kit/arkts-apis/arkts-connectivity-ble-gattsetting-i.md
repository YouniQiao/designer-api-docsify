# GattSetting

```TypeScript
interface GattSetting
```

Describes the parameters of a GATT connection.

**Since:** 26.0.0

<!--Device-ble-interface GattSetting--><!--Device-ble-interface GattSetting-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## autoConnect

```TypeScript
autoConnect?: boolean
```

Whether to directly connect to the remote device or automatically connect to the remote device when it is available. The value **true** indicates that the remote device is automatically connected when it is available, and the value **false** indicates that the remote device is directly connected. false

**Type:** boolean

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-GattSetting-autoConnect?: boolean--><!--Device-GattSetting-autoConnect?: boolean-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## transport

```TypeScript
transport?: BluetoothTransport
```

Transport type of the connection. The default value is **TRANSPORT_LE**.

**Type:** [BluetoothTransport](arkts-connectivity-ble-bluetoothtransport-t.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-GattSetting-transport?: BluetoothTransport--><!--Device-GattSetting-transport?: BluetoothTransport-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
