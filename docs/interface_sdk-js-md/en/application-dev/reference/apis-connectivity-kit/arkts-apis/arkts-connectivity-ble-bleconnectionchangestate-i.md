# BLEConnectionChangeState

```TypeScript
interface BLEConnectionChangeState
```

Defines the connection status of the GATT profile.

**Since:** 10

<!--Device-ble-interface BLEConnectionChangeState--><!--Device-ble-interface BLEConnectionChangeState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## deviceId

```TypeScript
deviceId: string
```

Peer Bluetooth device address. Example: XX:XX:XX:XX:XX:XX

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-BLEConnectionChangeState-deviceId: string--><!--Device-BLEConnectionChangeState-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## reason

```TypeScript
reason?: GattDisconnectReason
```

Reason why the GATT connection is disconnected. This parameter is available only when the connection status is [STATE_DISCONNECTED](arkts-connectivity-constant-profileconnectionstate-e.md). Otherwise, the default value **undefined** is used.

**Type:** [GattDisconnectReason](arkts-connectivity-ble-gattdisconnectreason-e.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-BLEConnectionChangeState-reason?: GattDisconnectReason--><!--Device-BLEConnectionChangeState-reason?: GattDisconnectReason-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## reasonMessage

```TypeScript
reasonMessage?: string
```

Reason why the GATT connection is disconnected. This parameter is available only when the connection status is [STATE_DISCONNECTED](arkts-connectivity-constant-profileconnectionstate-e.md). Otherwise, the default value **undefined** is used. For example, if the local end proactively disconnects the connection, **0X16_LOCAL_HOST** is returned.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-BLEConnectionChangeState-reasonMessage?: string--><!--Device-BLEConnectionChangeState-reasonMessage?: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## state

```TypeScript
state: ProfileConnectionState
```

Connection status of the GATT profile.

**Type:** [ProfileConnectionState](arkts-connectivity-ble-profileconnectionstate-t.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-BLEConnectionChangeState-state: ProfileConnectionState--><!--Device-BLEConnectionChangeState-state: ProfileConnectionState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
