# setAppNetAccessPolicy

## Modules to Import

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## setAppNetAccessPolicy

```TypeScript
function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>
```

Sets the network access policy of this application (that is, whether the application is allowed to access the Internet over Wi-Fi and cellular networks). This API uses a promise to return the result.

> **NOTE:** 
> 
> - This policy takes effect together with the user settings: if the user has forbidden this application from using a network of the corresponding type in Settings, this application cannot use that network no matter how this API is set. The application can access a network only when both the user settings and the settings of this API allow it.
> - This policy is stored only in memory and does not modify the network access policy configured by the user. The policy becomes invalid after the application process exits.
> - A successful call of this API does not necessarily mean that the policy has taken effect. To query the policy that actually takes effect, call [getAppNetAccessPolicy()](arkts-network-policy-getappnetaccesspolicy-f.md).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-policy-function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>--><!--Device-policy-function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md) | Yes | Network access policy to be set. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
