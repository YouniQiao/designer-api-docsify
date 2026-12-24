# generateTaskIdentity (System API)

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## generateTaskIdentity

```TypeScript
export function generateTaskIdentity(taskIdentityInfo: TaskIdentityInfo): Promise<TaskIdentity>
```

Generates a task ID for an agent command. The function generates the ID based on the identity of the caller and basic task attributes, such as the task ID and task expiration time. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.QUERY_TOOL_PERMISSIONS](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionquery_tool_permissions)

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-abilityToolAccessCtrl-export function generateTaskIdentity(taskIdentityInfo: TaskIdentityInfo): Promise<TaskIdentity>--><!--Device-abilityToolAccessCtrl-export function generateTaskIdentity(taskIdentityInfo: TaskIdentityInfo): Promise<TaskIdentity>-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| taskIdentityInfo | [TaskIdentityInfo](arkts-ability-abilitytoolaccessctrl-taskidentityinfo-i-sys.md) | Yes | Information about the task whose ID is to be generated. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[TaskIdentity](arkts-ability-abilitytoolaccessctrl-taskidentity-i-sys.md)&gt; | Promise object, which returns the generated task ID(TaskIdentity), including the task attributes, ID information, and challenge value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [24010000](../errorcode-abilityToolAccessCtrl-sys.md#24010000-invalid-parameter) | Invalid parameter. TaskId is empty, etc. |
| [24010001](../errorcode-abilityToolAccessCtrl-sys.md#24010001-system-service-abnormal) | Service is abnormal. Possible cause: IPC failed. |
| [24010002](../errorcode-abilityToolAccessCtrl-sys.md#24010002-internal-service-error) | Common internal error. Possible cause: dependent service unavailable, resource access failure, etc. |
