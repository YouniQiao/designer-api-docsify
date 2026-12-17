# onDefaultHttpProxy

## Modules to Import

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## onDefaultHttpProxy

```TypeScript
function onDefaultHttpProxy(callback: Callback<HttpProxy>): void
```

Subscribes to changes in the current default HTTP proxy. The application proxy takes precedence over the global proxy, according to the same selection rules as [getDefaultHttpProxy](arkts-network-connection-getdefaulthttpproxy-f.md).

> **NOTE:** 
> 
> - The callback is invoked immediately after registration with the current effective proxy. If no proxy is effective, an empty proxy is returned. If the proxy cannot be queried at registration time, the immediate callback is not invoked.
> - The callback is invoked when the default proxy address, port, or bypass list changes.
> - Multiple different callbacks can be registered.
> - The callback provides only **host**, **port**, and **exclusionList**, without the proxy username or password.
> - If the same callback is registered again, only the first registration takes effect, and the immediate callback is not invoked again.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function onDefaultHttpProxy(callback: Callback<HttpProxy>): void--><!--Device-connection-function onDefaultHttpProxy(callback: Callback<HttpProxy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | Yes | Callback used to return the current effective default proxy information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
