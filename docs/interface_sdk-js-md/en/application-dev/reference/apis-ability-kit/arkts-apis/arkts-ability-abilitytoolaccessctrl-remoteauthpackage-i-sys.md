# RemoteAuthPackage (System API)

```TypeScript
interface RemoteAuthPackage
```

Indicates a remote authorization package.

**Since:** 26.0.1

<!--Device-abilityToolAccessCtrl-interface RemoteAuthPackage--><!--Device-abilityToolAccessCtrl-interface RemoteAuthPackage-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## challenge

```TypeScript
challenge: string
```

Anti-replay challenge value, which is used to verify the validity of a ticket.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteAuthPackage-challenge: string--><!--Device-RemoteAuthPackage-challenge: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## remoteMessage

```TypeScript
remoteMessage: string
```

Remote message, which is used to transmit remote authorization information.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteAuthPackage-remoteMessage: string--><!--Device-RemoteAuthPackage-remoteMessage: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## ticket

```TypeScript
ticket: string
```

Ticket character string, which is used for permission verification.

**Type:** string

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteAuthPackage-ticket: string--><!--Device-RemoteAuthPackage-ticket: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
