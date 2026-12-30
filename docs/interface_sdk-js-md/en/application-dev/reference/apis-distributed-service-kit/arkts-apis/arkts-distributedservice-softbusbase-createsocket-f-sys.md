# createSocket (System API)

## Modules to Import

```TypeScript
import { softbusBase } from '@kit.DistributedServiceKit';
```

## createSocket

```TypeScript
function createSocket(info: SocketInfo): number
```

Initialize the connection socket based on the provided information.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.ACCESS_SOFTBUS_SYS_HAP](../../../security/AccessToken/permissions-for-system-apps.md#ohospermissionaccess_softbus_sys_hap) and [ohos.permission.DISTRIBUTED_DATASYNC](../../../security/AccessToken/permissions-for-all-user.md#ohospermissiondistributed_datasync)

**Model restriction:** This API can be used only in the stage model.

<!--Device-softbusBase-function createSocket(info: SocketInfo): int--><!--Device-softbusBase-function createSocket(info: SocketInfo): int-End-->

**System capability:** SystemCapability.Communication.SoftBus.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [SocketInfo](arkts-distributedservice-softbusbase-socketinfo-i-sys.md) | Yes | The socket information containing local network details. |

**Return value:**

| Type | Description |
| --- | --- |
| number | Returns the socket ID if initialized successfully; otherwise returns an error code. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [2000001](../errorcode-conversation.md#2000001-internal-error) | Internal error. |
| [2000002](../errorcode-softbusBase.md#2000002-calling-sequence-error) | Caller error. |
| 2000004 | socket resource out of limit, max allowance = 20. |
