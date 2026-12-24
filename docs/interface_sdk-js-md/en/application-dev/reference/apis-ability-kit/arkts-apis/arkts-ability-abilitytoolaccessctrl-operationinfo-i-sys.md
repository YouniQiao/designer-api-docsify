# OperationInfo (System API)

```TypeScript
interface OperationInfo
```

Indicates the operation information.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface OperationInfo--><!--Device-abilityToolAccessCtrl-interface OperationInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## info

```TypeScript
info: CliCmdInfo | Permissions
```

Operation details. When operationType is set to CLI, the value of info is CliCmdInfo. When operationType is set to API, info indicates the permission name. If the value of operationType does not match the value of info, the parameter is incorrect.

**Type:** [CliCmdInfo](arkts-ability-abilitytoolaccessctrl-clicmdinfo-i.md) &#124; [Permissions](arkts-ability-permissions-t.md)

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-OperationInfo-info: CliCmdInfo | Permissions--><!--Device-OperationInfo-info: CliCmdInfo | Permissions-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## operationType

```TypeScript
operationType: OperationType
```

Operation type, which indicates whether the operation is a CLI command or an API interface.

**Type:** OperationType

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-OperationInfo-operationType: OperationType--><!--Device-OperationInfo-operationType: OperationType-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
