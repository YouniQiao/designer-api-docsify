# onAppNetAccessPolicyChange

## Modules to Import

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## onAppNetAccessPolicyChange

```TypeScript
function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void
```

Register the callback when the network access policy of the application changes.

Apps can only listen to their own network access permission changes. A callback notification is triggered when a user changes the network access permission on the Settings &gt; Mobile networks &gt; Traffic Management &gt; App Networking page. The latest network access policy of the app is returned.

> **NOTE:** 
> 
> - If the same callback is registered multiple times, only the last registration takes effect. If different callbacks are registered, all callbacks are called when the event occurs.
> - Registering this event does not call back the current network access policy immediately. To obtain the current network access policy, call [getNetAccessPolicy()](arkts-network-policy-getnetaccesspolicy-f.md) as required.or [getAppNetAccessPolicy()](arkts-network-policy-getappnetaccesspolicy-f.md).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-policy-function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void--><!--Device-policy-function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | Yes | Callback for returning results. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2100001](../errorcode-net-connection.md#2100001-invalid-parameter-value) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
