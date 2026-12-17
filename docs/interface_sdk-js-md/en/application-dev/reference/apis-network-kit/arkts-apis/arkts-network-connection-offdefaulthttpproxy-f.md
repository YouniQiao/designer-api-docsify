# offDefaultHttpProxy

## Modules to Import

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## offDefaultHttpProxy

```TypeScript
function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void
```

Unsubscribes from changes in the current default HTTP proxy for this application.

> **NOTE:** 
> 
> If unsubscription fails due to insufficient permissions, the original callback remains active. Try again after
> obtaining the required permission.

**Since:** 26.1.0

**Required permissions:** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void--><!--Device-connection-function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | No | Callback passed to [onDefaultHttpProxy](arkts-network-connection-ondefaulthttpproxy-f.md). If specified, only its subscription is canceled. If omitted or explicitly set to **undefined**, all default proxy callbacks registered by the current application are canceled. Default value: undefined. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
