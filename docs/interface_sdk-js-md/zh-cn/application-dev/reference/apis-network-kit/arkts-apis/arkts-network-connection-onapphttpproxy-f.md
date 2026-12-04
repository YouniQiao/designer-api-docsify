# onAppHttpProxy

## 导入模块

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## onAppHttpProxy

```TypeScript
function onAppHttpProxy(callback: Callback<HttpProxy>): void
```

订阅当前应用的HTTP代理变化。

> **说明：** 
> 
> - 注册后立即回调当前应用的代理配置；未配置应用代理时返回空代理。
> - 调用[setAppHttpProxy](arkts-network-connection-setapphttpproxy-f.md)后，应用代理的地址、端口、旁路列表中任意一个发生变化时，触发回调。
> - 可同时注册多个不同的回调函数。
> - 回调只提供host、port和exclusionList，不提供代理用户名和密码。
> - 重复注册同一个回调函数时，仅首次注册生效，且不会重复触发注册时的立即回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function onAppHttpProxy(callback: Callback<HttpProxy>): void--><!--Device-connection-function onAppHttpProxy(callback: Callback<HttpProxy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | 是 | 回调函数，返回当前应用代理信息。 |
