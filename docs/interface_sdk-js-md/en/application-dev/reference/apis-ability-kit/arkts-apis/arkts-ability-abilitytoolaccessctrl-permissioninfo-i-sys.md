# PermissionInfo (System API)

```TypeScript
interface PermissionInfo
```

Indicates the permission information.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface PermissionInfo--><!--Device-abilityToolAccessCtrl-interface PermissionInfo-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## authStatusInfo

```TypeScript
authStatusInfo?: AuthStatusInfo
```

Authorization status information. This parameter is used as an output parameter. When PermissionInfo is used as an input parameter, this parameter does not need to be transferred. If PermissionInfo is transferred, it is ignored. Default value: undefined.

**Type:** [AuthStatusInfo](arkts-ability-abilitytoolaccessctrl-authstatusinfo-i-sys.md)

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionInfo-authStatusInfo?: AuthStatusInfo--><!--Device-PermissionInfo-authStatusInfo?: AuthStatusInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
