# TicketQueryResult

```TypeScript
interface TicketQueryResult
```

Indicates the ticket query result.

**Since:** 26.1.0

<!--Device-abilityToolAccessCtrl-interface TicketQueryResult--><!--Device-abilityToolAccessCtrl-interface TicketQueryResult-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## permissionResults

```TypeScript
permissionResults: PermissionInfo[]
```

Permission status result list. When the user has not granted the required permissions for the CLI tool, the list of permissions that need to be granted and their status are returned.

**Type:** [PermissionInfo](arkts-ability-abilitytoolaccessctrl-permissioninfo-i.md)[]

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketQueryResult-permissionResults: PermissionInfo[]--><!--Device-TicketQueryResult-permissionResults: PermissionInfo[]-End-->

**System capability:** SystemCapability.Security.Asset

## ticket

```TypeScript
ticket: string
```

Ticket character string, which is used for permission verification. When the user has granted all required permissions, the authenticated ticket is returned. This item is an empty string when the user has not authorized the ownership limit.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketQueryResult-ticket: string--><!--Device-TicketQueryResult-ticket: string-End-->

**System capability:** SystemCapability.Security.Asset
