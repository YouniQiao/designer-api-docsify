# registerTask

## 导入模块

```TypeScript
import { backgroundLoader } from '@kit.BackgroundTasksKit';
```

## registerTask

```TypeScript
function registerTask(taskInfo: TaskInfo): void
```

注册后台加载任务。使用 callee.on(ON_START)来接受系统测触发的任务

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.KEEP_BACKGROUND_RUNNING](../../../security/AccessToken/permissions-for-all.md#ohospermissionkeep_background_running)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-backgroundLoader-function registerTask(taskInfo: TaskInfo): void--><!--Device-backgroundLoader-function registerTask(taskInfo: TaskInfo): void-End-->

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| taskInfo | [TaskInfo](arkts-backgroundtasks-backgroundloader-taskinfo-i.md) | 是 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9710001](../errorcode-backgroundLoader.md#9710001-内存操作失败) | Memory operation failed. |
| [9710002](../errorcode-backgroundLoader.md#9710002-parcel读写操作失败) | Parcel operation failed. |
| [9710003](../errorcode-backgroundLoader.md#9710003-后台加载系统服务操作失败) | Background loader service operation failed. |
| [9710004](../errorcode-backgroundLoader.md#9710004-参数校验失败) | Parameter error. |
| [9710005](../errorcode-backgroundLoader.md#9710005-后台加载失败) | Background load failed. |
| [9700006](../errorcode-workScheduler.md#9700006-执行频率参数校验失败) | Background load prohibited. |
