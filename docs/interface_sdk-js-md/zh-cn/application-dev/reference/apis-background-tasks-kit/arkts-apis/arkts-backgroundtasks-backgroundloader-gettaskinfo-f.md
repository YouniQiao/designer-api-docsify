# getTaskInfo

## 导入模块

```TypeScript
import { backgroundLoader } from '@kit.BackgroundTasksKit';
```

## getTaskInfo

```TypeScript
function getTaskInfo(taskId: number): Promise<TaskInfo>
```

获取后台预取任务信息。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.KEEP_BACKGROUND_RUNNING](../../../security/AccessToken/permissions-for-all.md#ohospermissionkeep_background_running)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-backgroundLoader-function getTaskInfo(taskId: int): Promise<TaskInfo>--><!--Device-backgroundLoader-function getTaskInfo(taskId: int): Promise<TaskInfo>-End-->

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| taskId | number | 是 | 后台加载任务id。<br>取值范围为全体整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[TaskInfo](arkts-backgroundtasks-backgroundloader-taskinfo-i.md)&gt; | Promise对象，返回后台加载任务信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [9710001](../errorcode-backgroundLoader.md#9710001-内存操作失败) | Memory operation failed. |
| [9710002](../errorcode-backgroundLoader.md#9710002-parcel读写操作失败) | Parcel operation failed. |
| [9710003](../errorcode-backgroundLoader.md#9710003-后台加载系统服务操作失败) | Background loader service operation failed. |
| [9710004](../errorcode-backgroundLoader.md#9710004-参数校验失败) | Parameter error. |
| [9710006](../errorcode-backgroundLoader.md#9710006-禁止执行后台加载) | Background load prohibited. |
