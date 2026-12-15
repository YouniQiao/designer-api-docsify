# StateChangeParam

```TypeScript
export interface StateChangeParam
```

Defines the parameters for the profile connection status change between the local and peer Bluetooth devices.

**Since:** 10

<!--Device-baseProfile-export interface StateChangeParam--><!--Device-baseProfile-export interface StateChangeParam-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { baseProfile } from '@kit.ConnectivityKit';
```

## cause

```TypeScript
cause: DisconnectCause
```

Reason of profile disconnection.

**Type:** [DisconnectCause](arkts-connectivity-baseprofile-disconnectcause-e.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-StateChangeParam-cause: DisconnectCause--><!--Device-StateChangeParam-cause: DisconnectCause-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## deviceId

```TypeScript
deviceId: string
```

Address of the peer device, for example, XX:XX:XX:XX:XX:XX.

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-StateChangeParam-deviceId: string--><!--Device-StateChangeParam-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## role

```TypeScript
role?: PanRole
```

[PAN](../../../connectivity/bluetooth/terminology.md#pan) role of the current peer device. This field is returned only when the PAN profile connection status changes. It does not exist in non-PAN scenarios.

**Type:** [PanRole](arkts-connectivity-baseprofile-panrole-e.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-StateChangeParam-role?: PanRole--><!--Device-StateChangeParam-role?: PanRole-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## state

```TypeScript
state: ProfileConnectionState
```

Profile connection status.

**Type:** [ProfileConnectionState](arkts-connectivity-baseprofile-profileconnectionstate-t.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-StateChangeParam-state: ProfileConnectionState--><!--Device-StateChangeParam-state: ProfileConnectionState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
