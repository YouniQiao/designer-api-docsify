# BondStateParam

```TypeScript
interface BondStateParam
```

Describes the parameter structure of the pairing state result.

**Since:** 10

<!--Device-connection-interface BondStateParam--><!--Device-connection-interface BondStateParam-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## cause

```TypeScript
cause: UnbondCause
```

Reason why the pairing fails.

**Type:** [UnbondCause](arkts-connectivity-connection-unbondcause-e.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-BondStateParam-cause: UnbondCause--><!--Device-BondStateParam-cause: UnbondCause-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## causeMessage

```TypeScript
causeMessage?: string
```

Specific reason why the pairing fails. For example, when the local service proactively deletes the pairing, **USER_REMOVED** is returned.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-BondStateParam-causeMessage?: string--><!--Device-BondStateParam-causeMessage?: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## deviceId

```TypeScript
deviceId: string
```

Address of the peer device.

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-BondStateParam-deviceId: string--><!--Device-BondStateParam-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## state

```TypeScript
state: BondState
```

Pairing status.

**Type:** [BondState](arkts-connectivity-connection-bondstate-e.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

<!--Device-BondStateParam-state: BondState--><!--Device-BondStateParam-state: BondState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
