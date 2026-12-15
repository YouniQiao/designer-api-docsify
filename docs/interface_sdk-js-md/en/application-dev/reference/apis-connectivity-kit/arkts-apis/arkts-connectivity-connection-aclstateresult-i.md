# AclStateResult

```TypeScript
interface AclStateResult
```

Describes the parameter structure of the ACL connection state.

**Since:** 26.0.0

<!--Device-connection-interface AclStateResult--><!--Device-connection-interface AclStateResult-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { connection } from '@kit.ConnectivityKit';
```

## deviceId

```TypeScript
deviceId: string
```

Address of the peer device, for example, "XX:XX:XX:XX:XX:XX".

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AclStateResult-deviceId: string--><!--Device-AclStateResult-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## state

```TypeScript
state: AclState
```

Connection status.

**Type:** [AclState](arkts-connectivity-connection-aclstate-e.md)

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-AclStateResult-state: AclState--><!--Device-AclStateResult-state: AclState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
