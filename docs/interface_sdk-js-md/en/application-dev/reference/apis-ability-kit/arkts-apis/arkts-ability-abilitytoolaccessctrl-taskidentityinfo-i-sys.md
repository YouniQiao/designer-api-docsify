# TaskIdentityInfo (System API)

```TypeScript
interface TaskIdentityInfo
```

Input parameter of the task ID, including the task ID, expiration time, and execution type. This parameter is used to generate the challenge value or task ID.

**Since:** 26.1.0

<!--Device-abilityToolAccessCtrl-interface TaskIdentityInfo--><!--Device-abilityToolAccessCtrl-interface TaskIdentityInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## allowableDuration

```TypeScript
allowableDuration?: number
```

Validity period of the trusted possession authentication credential. The unit is millisecond. Value range:(0, 86400000]. Default value: 600000.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-allowableDuration?: number--><!--Device-TaskIdentityInfo-allowableDuration?: number-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## allowScreenLockExecution

```TypeScript
allowScreenLockExecution: boolean
```

Whether task is allowed to execute under screen locks.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-allowScreenLockExecution: boolean--><!--Device-TaskIdentityInfo-allowScreenLockExecution: boolean-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## authToken

```TypeScript
authToken?: Uint8Array
```

Authentication credential for trusted holdings. The value contains a maximum of 4096 bytes. Default value: null.

**Type:** Uint8Array

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-authToken?: Uint8Array--><!--Device-TaskIdentityInfo-authToken?: Uint8Array-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## executeType

```TypeScript
executeType: ExecuteType
```

Task execute type.

**Type:** [ExecuteType](arkts-ability-abilitytoolaccessctrl-executetype-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-executeType: ExecuteType--><!--Device-TaskIdentityInfo-executeType: ExecuteType-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## taskExpireTime

```TypeScript
taskExpireTime: number
```

Time when a task expires. The unit is second. Value range: -1 or a positive integer. - 1 indicates that there is no expiration time.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-taskExpireTime: number--><!--Device-TaskIdentityInfo-taskExpireTime: number-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## taskId

```TypeScript
taskId: string
```

Task ID.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TaskIdentityInfo-taskId: string--><!--Device-TaskIdentityInfo-taskId: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
