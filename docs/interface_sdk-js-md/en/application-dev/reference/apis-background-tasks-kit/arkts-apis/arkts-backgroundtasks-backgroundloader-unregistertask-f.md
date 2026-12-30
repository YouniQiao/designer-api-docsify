# unregisterTask

## Modules to Import

```TypeScript
import { backgroundLoader } from '@kit.BackgroundTasksKit';
```

## unregisterTask

```TypeScript
function unregisterTask(taskInfo: TaskInfo): Promise<void>
```

Unregister background load task.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.KEEP_BACKGROUND_RUNNING](../../../security/AccessToken/permissions-for-all.md#ohospermissionkeep_background_running)

**Model restriction:** This API can be used only in the stage model.

<!--Device-backgroundLoader-function unregisterTask(taskInfo: TaskInfo): Promise<void>--><!--Device-backgroundLoader-function unregisterTask(taskInfo: TaskInfo): Promise<void>-End-->

**System capability:** SystemCapability.ResourceSchedule.WorkScheduler

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| taskInfo | [TaskInfo](arkts-backgroundtasks-backgroundloader-taskinfo-i.md) | Yes |  |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 9710001 | Memory operation failed. |
| 9710002 | Parcel operation failed. |
| 9710003 | Background loader service operation failed. |
| 9710004 | Parameter error. |
| 9710005 | Background load failed. |
| 9710006 | Background load prohibited. |
