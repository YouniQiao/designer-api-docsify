# sendBytes (System API)

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## sendBytes

```TypeScript
function sendBytes(socketId: number, data: ArrayBuffer): Promise<number>
```

Send byte data through the specified socket.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**Model restriction:** This API can be used only in the stage model.

<!--Device-softbusBase-function sendBytes(socketId: int, data: ArrayBuffer): Promise<int>--><!--Device-softbusBase-function sendBytes(socketId: int, data: ArrayBuffer): Promise<int>-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socketId | number | Yes | The socket ID. <br>Unit: Bytes. The value should be an integer. |
| data | ArrayBuffer | Yes | The byte data to be sent. <br>The maximum length is 4194304 and cannot be empty. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise used to return the result of byte sending. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [203](../../errorcode-universal.md#203-system-function-prohibited-by-enterprise-management-policies) | This function is prohibited by enterprise management policies. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-internal-error) | Internal error. |
| 2005003 | Data too long. |
| 2005004 | Send failed. |
