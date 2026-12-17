# triggerUserReply（系统接口）

## 导入模块

```TypeScript
import { notificationSubscribe } from '@kit.NotificationKit';
```

## triggerUserReply

```TypeScript
function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>
```

触发用户向应用程序进行回复。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.NOTIFICATION_CONTROLLER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-notificationSubscribe-function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>--><!--Device-notificationSubscribe-function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>-End-->

**系统能力：** SystemCapability.Notification.Notification

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| operationName | string | 是 | 操作名称。当前仅支持**com.ohos.liveview.userReply**。 |
| hashcode | string | 是 | 通知唯一ID。 即[onConsume](arkts-notification-notificationsubscriber-i-sys.md#onconsume)回调所接收的[SubscribeCallbackData](arkts-notification-notificationsubscriber-subscribecallbackdata-i-sys.md)对象中，[NotificationRequest](arkts-notification-notificationrequest-i.md)对象的唯一ID。 |
| operationInfo | [OperationInfo](arkts-notification-notificationsubscribe-operationinfo-i-sys.md) | 是 | 操作信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [1600001](../errorcode-notification.md#1600001-内部错误) | Internal error. Possible causes: 1. The notification service is stopping or running out of memory. 2. The time service is unavailable, so the timeout for the reply could not be scheduled. |
| [1600002](../errorcode-notification.md#1600002-序列化或反序列化错误) | Marshalling or unmarshalling error. |
| [1600003](../errorcode-notification.md#1600003-连接通知服务失败) | Failed to connect to the service. |
| [1600007](../errorcode-notification.md#1600007-通知不存在) | The notification does not exist. |
| [1600010](../errorcode-notification.md#1600010-分布式操作失败) | Reply operation failed. |
| [1600021](../errorcode-notification.md#1600021-跨设备通信超时) | Reply operation timed out. |
