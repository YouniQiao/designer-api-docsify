# RemoteInfo (System API)

```TypeScript
interface RemoteInfo
```

Indicates the information about the remote device.

**Since:** 26.0.1

<!--Device-abilityToolAccessCtrl-interface RemoteInfo--><!--Device-abilityToolAccessCtrl-interface RemoteInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## domainId

```TypeScript
domainId: string
```

Domain ID.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteInfo-domainId: string--><!--Device-RemoteInfo-domainId: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## remoteControlParams

```TypeScript
remoteControlParams?: RemoteControlParams
```

Interaction parameters in remote control, including the anti-replay challenge value and remote control credential.

**Type:** [RemoteControlParams](arkts-ability-abilitytoolaccessctrl-remotecontrolparams-i-sys.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteInfo-remoteControlParams?: RemoteControlParams--><!--Device-RemoteInfo-remoteControlParams?: RemoteControlParams-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## remoteId

```TypeScript
remoteId: string
```

Remote device ID, which uniquely identifies a remote device.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteInfo-remoteId: string--><!--Device-RemoteInfo-remoteId: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## role

```TypeScript
role: Role
```

Indicates whether a device is a master device or a controlled device.

**Type:** [Role](arkts-ability-abilitytoolaccessctrl-role-e-sys.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteInfo-role: Role--><!--Device-RemoteInfo-role: Role-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
