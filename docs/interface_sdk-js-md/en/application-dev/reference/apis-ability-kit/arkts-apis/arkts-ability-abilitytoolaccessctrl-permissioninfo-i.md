# PermissionInfo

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

## permission

```TypeScript
permission: string
```

Permission name. Valid permission names can be queried in the application permission list.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionInfo-permission: string--><!--Device-PermissionInfo-permission: string-End-->

**System capability:** SystemCapability.Security.Asset

## permissionStatus

```TypeScript
permissionStatus: abilityAccessCtrl.PermissionStatus
```

Permission status.

**Type:** [abilityAccessCtrl.PermissionStatus](arkts-ability-abilityaccessctrl-permissionstatus-e.md)

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionInfo-permissionStatus: abilityAccessCtrl.PermissionStatus--><!--Device-PermissionInfo-permissionStatus: abilityAccessCtrl.PermissionStatus-End-->

**System capability:** SystemCapability.Security.Asset
