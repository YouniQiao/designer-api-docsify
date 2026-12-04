# onAppHttpProxy

## Modules to Import

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## onAppHttpProxy

```TypeScript
function onAppHttpProxy(callback: Callback<HttpProxy>): void
```

Subscribes to changes in the current application's HTTP proxy.

> **NOTE:** 
> 
> - The callback is invoked immediately after registration with the current application proxy configuration. If no application proxy is configured, an empty proxy is returned.
> - After [setAppHttpProxy](arkts-network-connection-setapphttpproxy-f.md) is called, the callback is invoked when the proxy address, port, or bypass list changes.
> - Multiple different callbacks can be registered.
> - The callback provides only **host**, **port**, and **exclusionList**, without the proxy username or password.
> - If the same callback is registered again, only the first registration takes effect, and the immediate callback is not invoked again.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function onAppHttpProxy(callback: Callback<HttpProxy>): void--><!--Device-connection-function onAppHttpProxy(callback: Callback<HttpProxy>): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | Yes | Callback used to return the current application proxy information. |
