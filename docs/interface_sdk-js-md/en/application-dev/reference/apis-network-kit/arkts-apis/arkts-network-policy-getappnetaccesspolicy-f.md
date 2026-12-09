# getAppNetAccessPolicy

## Modules to Import

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## getAppNetAccessPolicy

```TypeScript
function getAppNetAccessPolicy(): Promise<NetAccessPolicy>
```

Queries the network access policy that actually takes effect for this application (the combined result of the policy set by the user and the policy set by the application). This API uses a promise to return the result.

> **NOTE:** 
> 
> This API returns the combined network access policy that takes effect after the application calls
> [setAppNetAccessPolicy()](arkts-network-policy-setappnetaccesspolicy-f.md), while
> [getNetAccessPolicy()](arkts-network-policy-getnetaccesspolicy-f.md) returns the switch status on the
> **Settings
> Manage data usage
> Data usage
> Network access** screen. The results of the two APIs may differ.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-policy-function getAppNetAccessPolicy(): Promise<NetAccessPolicy>--><!--Device-policy-function getAppNetAccessPolicy(): Promise<NetAccessPolicy>-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | Promise used to return the network access policy that actually takes effect for the application. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
