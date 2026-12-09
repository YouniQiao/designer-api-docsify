# offAppNetAccessPolicyChange

## Modules to Import

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## offAppNetAccessPolicyChange

```TypeScript
function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void
```

Callback when the network access policy of the deregistration application changes. After deregistration, the specified callback will no longer be invoked when the network access policy of the application changes.

> **NOTE:** 
> 
> If the callback parameter is specified, only the specified callback is deregistered. If the callback parameter is
> not specified, all callbacks registered through
> [onAppNetAccessPolicyChange()](arkts-network-policy-onappnetaccesspolicychange-f.md) are deregistered.
> If the callback to be deregistered is not registered, the operation will be ignored and no error will be thrown.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-policy-function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void--><!--Device-policy-function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | No | Callback that needs to be deregistered. If this parameter is not specified, all callbacks registered for the specified event type are unregistered. The callback type must be the same as the type specified in [onAppNetAccessPolicyChange()](arkts-network-policy-onappnetaccesspolicychange-f.md). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2100001](../errorcode-net-connection.md#2100001-invalid-parameter-value) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
