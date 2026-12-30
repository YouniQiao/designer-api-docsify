# close (System API)

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## close

```TypeScript
function close(socketId: number): void
```

Disconnect with the specified socket.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**Model restriction:** This API can be used only in the stage model.

<!--Device-softbusBase-function close(socketId: int): void--><!--Device-softbusBase-function close(socketId: int): void-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| socketId | number | Yes | The socket ID to shutdown. <br>The value should be an integer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
