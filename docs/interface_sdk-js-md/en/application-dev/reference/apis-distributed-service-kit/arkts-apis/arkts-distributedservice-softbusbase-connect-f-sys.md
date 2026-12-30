# connect (System API)

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## connect

```TypeScript
function connect(socketId: number, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<number>
```

Connect to another device via socket with the specified connection options.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**Model restriction:** This API can be used only in the stage model.

<!--Device-softbusBase-function connect(socketId: int, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<int>--><!--Device-softbusBase-function connect(socketId: int, connectionConfig: ConnectionConfig[], userData?: ArrayBuffer): Promise<int>-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socketId | number | Yes | The socket ID to connect. <br>The value should be an integer. |
| connectionConfig | [ConnectionConfig](arkts-distributedservice-softbusbase-connectionconfig-i-sys.md)[] | Yes | The connection options containing QoS type and value. |
| userData | ArrayBuffer | No | The user data to be sent during connection. If userData is null, the data in EventCallbackInfo will be null. <br>The maximum length is 255 and cannot be empty. Default value: This parameter is optional and contains a maximum of 255 characters. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise used to return the connection result. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [203](../../errorcode-universal.md#203-system-function-prohibited-by-enterprise-management-policies) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-internal-error) | Internal error. |
| [2000002](../errorcode-softbusBase.md#2000002-calling-sequence-error) | Caller error. |
| [2000003](../errorcode-softbusBase.md#2000003-temporary-error) | Temporary error, can retry. |
| 2005001 | Remote socket not created, do not retry. |
| 2005002 | Operation cancelled by user. |
