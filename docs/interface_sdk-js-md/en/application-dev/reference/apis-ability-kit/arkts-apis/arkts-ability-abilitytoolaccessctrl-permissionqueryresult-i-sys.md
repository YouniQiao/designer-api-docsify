# PermissionQueryResult (System API)

```TypeScript
interface PermissionQueryResult
```

Indicates the permission query result.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface PermissionQueryResult--><!--Device-abilityToolAccessCtrl-interface PermissionQueryResult-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## needDialog

```TypeScript
needDialog: boolean
```

Indicates whether a pop-up window is required. The value true indicates that a pop-up window is required to request user authorization. The value false indicates that a pop-up window is not required.

**Type:** boolean

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQueryResult-needDialog: boolean--><!--Device-PermissionQueryResult-needDialog: boolean-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## permissionResults

```TypeScript
permissionResults: PermissionInfo[]
```

Permission status result list.

**Type:** [PermissionInfo](arkts-ability-abilitytoolaccessctrl-permissioninfo-i.md)[]

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQueryResult-permissionResults: PermissionInfo[]--><!--Device-PermissionQueryResult-permissionResults: PermissionInfo[]-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## ticket

```TypeScript
ticket?: TicketInfo
```

Ticket information. When the input parameter permissionQuery.needTicket is set to true and the query is successful, ticket information is returned.

**Type:** [TicketInfo](arkts-ability-abilitytoolaccessctrl-ticketinfo-i-sys.md)

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQueryResult-ticket?: TicketInfo--><!--Device-PermissionQueryResult-ticket?: TicketInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
