# RemoteUserAuthItem (System API)

```TypeScript
interface RemoteUserAuthItem
```

Indicates the remote user license.

**Since:** 26.0.1

<!--Device-abilityToolAccessCtrl-interface RemoteUserAuthItem--><!--Device-abilityToolAccessCtrl-interface RemoteUserAuthItem-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## authResult

```TypeScript
authResult: string
```

Authorization result, indicating the authorization status of the permission. The value can be DENIED(User Not Authorized), GRATENED(Authorized), NOT_DETERMINED(Not Authorized), Invalid(Invalid Permission), or RESTRICTED(Restricted).

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteUserAuthItem-authResult: string--><!--Device-RemoteUserAuthItem-authResult: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## permission

```TypeScript
permission: string
```

Permission name. Valid permission names can be queried in the application permission list.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteUserAuthItem-permission: string--><!--Device-RemoteUserAuthItem-permission: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
