# AuthStatusInfo (System API)

```TypeScript
interface AuthStatusInfo
```

Indicates the authorization status.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface AuthStatusInfo--><!--Device-abilityToolAccessCtrl-interface AuthStatusInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## authStatus

```TypeScript
authStatus?: AuthStatus
```

Authorization status. When this parameter is used as an input parameter, this parameter does not need to be transferred. If this parameter is transferred, it will be ignored. When used as an output parameter, this parameter returns the actual authorization status, indicating the permission authorization result.

**Type:** [AuthStatus](arkts-ability-abilitytoolaccessctrl-authstatus-e-sys.md)

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatusInfo-authStatus?: AuthStatus--><!--Device-AuthStatusInfo-authStatus?: AuthStatus-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## flag

```TypeScript
flag?: number
```

Authorization flag, which is used to identify the attributes(such as authorization type and authorization persistence) related to permission authorization. This parameter does not need to be transferred when it is used as an input parameter. If it is transferred, it will be ignored. The default value is 0. The actual authorization flag is returned when it is used as an output parameter.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatusInfo-flag?: long--><!--Device-AuthStatusInfo-flag?: long-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
