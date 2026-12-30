# offClose（系统接口）

## 导入模块

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## offClose

```TypeScript
function offClose(socket: number, callback?: Callback<EventCallbackInfo>): void
```

取消注册断开连接事件的回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-softbusBase-function offClose(socket: int, callback?: Callback<EventCallbackInfo>): void--><!--Device-softbusBase-function offClose(socket: int, callback?: Callback<EventCallbackInfo>): void-End-->

**系统能力：** SystemCapability.Communication.SoftBus.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| socket | number | 是 | socket ID。<br>取值限定为整数。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[EventCallbackInfo](arkts-distributedservice-abilityconnectionmanager-eventcallbackinfo-i.md)&gt; | 否 | 要取消注册的回调。如果未指定，则取消注册给定类型和socket的所有回调。<br>默认值：默认行为：清除关闭事件的所有订阅。<br>默认行为：清除关闭事件的所有订阅。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-内部错误) | Internal error. |
