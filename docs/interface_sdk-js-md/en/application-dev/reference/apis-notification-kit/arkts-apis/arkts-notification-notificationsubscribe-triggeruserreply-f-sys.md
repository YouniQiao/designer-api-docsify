# triggerUserReply (System API)

## Modules to Import

```TypeScript
import { notificationSubscribe } from '@kit.NotificationKit';
```

## triggerUserReply

```TypeScript
function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>
```

Triggers a user reply to the application. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.NOTIFICATION_CONTROLLER](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionnotification_controller)

**Model restriction:** This API can be used only in the stage model.

<!--Device-notificationSubscribe-function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>--><!--Device-notificationSubscribe-function triggerUserReply(operationName: string, hashcode: string, operationInfo: OperationInfo): Promise<void>-End-->

**System capability:** SystemCapability.Notification.Notification

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| operationName | string | Yes | Operation name. Currently, only **com.ohos.liveview.userReply** is supported. |
| hashcode | string | Yes | Unique notification ID. It is the value of **hashCode** in the [NotificationRequest](arkts-notification-notificationrequest-i.md) object of [SubscribeCallbackData](arkts-notification-notificationsubscriber-subscribecallbackdata-i-sys.md) used in the [onConsume](arkts-notification-notificationsubscriber-i-sys.md#onconsume) callback. |
| operationInfo | [OperationInfo](arkts-notification-notificationsubscribe-operationinfo-i-sys.md) | Yes | Operation information. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [1600001](../errorcode-notification.md#1600001-internal-error) | Internal error. Possible causes: 1. The notification service is stopping or running out of memory. 2. The time service is unavailable, so the timeout for the reply could not be scheduled. |
| [1600002](../errorcode-notification.md#1600002-marshalling-or-unmarshalling-error) | Marshalling or unmarshalling error. |
| [1600003](../errorcode-notification.md#1600003-failed-to-connect-to-the-notification-service) | Failed to connect to the service. |
| [1600007](../errorcode-notification.md#1600007-notification-not-found) | The notification does not exist. |
| [1600010](../errorcode-notification.md#1600010-distributed-operation-failed) | Reply operation failed. |
| [1600021](../errorcode-notification.md#1600021-cross-device-communication-timeout) | Reply operation timed out. |
