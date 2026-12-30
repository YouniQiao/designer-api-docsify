# offConnect (System API)

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## offConnect

```TypeScript
function offConnect(socket: number, callback?: Callback<EventCallbackInfo>): void
```

Unregister the callback for connection events.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**Model restriction:** This API can be used only in the stage model.

<!--Device-softbusBase-function offConnect(socket: int, callback?: Callback<EventCallbackInfo>): void--><!--Device-softbusBase-function offConnect(socket: int, callback?: Callback<EventCallbackInfo>): void-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socket | number | Yes | The socket ID. <br>The value should be an integer. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[EventCallbackInfo](arkts-distributedservice-abilityconnectionmanager-eventcallbackinfo-i.md)&gt; | No | The callback to be unregistered. If not specified, all callbacks for the given type and socket are unregistered. <br>Default value: Default behavior: Clear all subscriptions of the connect event. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-internal-error) | Internal error. |
