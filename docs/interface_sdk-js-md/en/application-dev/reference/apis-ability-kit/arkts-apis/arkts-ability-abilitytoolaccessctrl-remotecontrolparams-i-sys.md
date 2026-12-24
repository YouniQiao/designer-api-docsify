# RemoteControlParams (System API)

```TypeScript
interface RemoteControlParams
```

Indicates the remote control interaction parameter.

**Since:** 26.0.1

<!--Device-abilityToolAccessCtrl-interface RemoteControlParams--><!--Device-abilityToolAccessCtrl-interface RemoteControlParams-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## challenge

```TypeScript
challenge?: string
```

Anti-replay challenge value, which is used to prevent replay attacks. The valid challenge value is obtained through the generateControlledDevicePackage interface. Default value: an empty string.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteControlParams-challenge?: string--><!--Device-RemoteControlParams-challenge?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## controlledDeviceName

```TypeScript
controlledDeviceName?: string
```

Indicates the name of the controlled device. Default value: an empty string.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteControlParams-controlledDeviceName?: string--><!--Device-RemoteControlParams-controlledDeviceName?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## controllerDeviceName

```TypeScript
controllerDeviceName?: string
```

Indicates the name of the master device. Default value: an empty string.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteControlParams-controllerDeviceName?: string--><!--Device-RemoteControlParams-controllerDeviceName?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## remoteControlTicket

```TypeScript
remoteControlTicket?: string
```

Remote control credential of a trusted device, which is used for authentication of trusted devices under the same account in remote control scenarios. Default value: an empty string.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteControlParams-remoteControlTicket?: string--><!--Device-RemoteControlParams-remoteControlTicket?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## signVerifyMsg

```TypeScript
signVerifyMsg?: string
```

Additional information required for signature authentication, such as the package name and module name of the invoker. Default value: an empty string.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteControlParams-signVerifyMsg?: string--><!--Device-RemoteControlParams-signVerifyMsg?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
