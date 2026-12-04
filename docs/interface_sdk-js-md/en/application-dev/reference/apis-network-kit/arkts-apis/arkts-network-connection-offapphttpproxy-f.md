# offAppHttpProxy

## Modules to Import

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## offAppHttpProxy

```TypeScript
function offAppHttpProxy(callback?: Callback<HttpProxy>): void
```

Unsubscribes from changes in the current application's HTTP proxy.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function offAppHttpProxy(callback?: Callback<HttpProxy>): void--><!--Device-connection-function offAppHttpProxy(callback?: Callback<HttpProxy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | No | Callback passed to [onAppHttpProxy](arkts-network-connection-onapphttpproxy-f.md). If specified, only its subscription is canceled. If omitted or explicitly set to **undefined**, all application proxy callbacks registered by the current application are canceled. Default value: undefined. |
