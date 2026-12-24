# PermissionQuery (System API)

```TypeScript
interface PermissionQuery
```

Indicates the permission query information.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface PermissionQuery--><!--Device-abilityToolAccessCtrl-interface PermissionQuery-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## callerTokenId

```TypeScript
callerTokenId?: number
```

TokenId of the invoking process. To query or authorize other processes, you can specify the tokenId of the target process. If this parameter is not transferred, the tokenId of the invoker process is obtained by default.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-callerTokenId?: long--><!--Device-PermissionQuery-callerTokenId?: long-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## domainId

```TypeScript
domainId?: string
```

Domain ID. If this parameter is not transferred, the current domain ID of the caller is used by default.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-domainId?: string--><!--Device-PermissionQuery-domainId?: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## needTicket

```TypeScript
needTicket?: boolean
```

Indicates whether to generate a ticket for local or remote authorization. The value true indicates that a ticket needs to be generated, and the value false indicates that a ticket does not need to be generated. If this parameter is set to true, ticket information is returned only when the query is successful. Default value: false.

**Type:** boolean

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-needTicket?: boolean--><!--Device-PermissionQuery-needTicket?: boolean-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## operationInfo

```TypeScript
operationInfo: OperationInfo[]
```

Indicates the operation information list, which specifies the CLI command or API to be queried.

**Type:** [OperationInfo](arkts-ability-abilitytoolaccessctrl-operationinfo-i-sys.md)[]

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-operationInfo: OperationInfo[]--><!--Device-PermissionQuery-operationInfo: OperationInfo[]-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## remoteInfo

```TypeScript
remoteInfo?: RemoteInfo
```

Remote device information, including the device role, device ID, and domain ID. Used in remote authorization scenarios.

**Type:** [RemoteInfo](arkts-ability-abilitytoolaccessctrl-remoteinfo-i-sys.md)

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-remoteInfo?: RemoteInfo--><!--Device-PermissionQuery-remoteInfo?: RemoteInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## taskIdentity

```TypeScript
taskIdentity?: TaskIdentity
```

Task ID, which is used for task authentication of agent commands. You can run the generateTaskIdentity command to obtain the value. Default value: null.

**Type:** [TaskIdentity](arkts-ability-abilitytoolaccessctrl-taskidentity-i-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-taskIdentity?: TaskIdentity--><!--Device-PermissionQuery-taskIdentity?: TaskIdentity-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## ticketExpireTimeMs

```TypeScript
ticketExpireTimeMs?: number
```

Ticket expiration time, in milliseconds. This parameter is valid only when needTicket is set to true. The value ranges from 1 to 60000(60 seconds) in common authorization scenarios. The value ranges from 1 to 86400000(24 hours) in long-term remote authorization scenarios. If the value exceeds the maximum, the error code 24010000 is returned. The default value is 10000.

**Type:** number

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-PermissionQuery-ticketExpireTimeMs?: long--><!--Device-PermissionQuery-ticketExpireTimeMs?: long-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
