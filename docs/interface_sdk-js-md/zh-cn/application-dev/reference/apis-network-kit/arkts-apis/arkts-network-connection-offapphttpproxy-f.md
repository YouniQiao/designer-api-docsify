# offAppHttpProxy

## 导入模块

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## offAppHttpProxy

```TypeScript
function offAppHttpProxy(callback?: Callback<HttpProxy>): void
```

取消订阅当前应用的HTTP代理变化。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function offAppHttpProxy(callback?: Callback<HttpProxy>): void--><!--Device-connection-function offAppHttpProxy(callback?: Callback<HttpProxy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | 否 | 回调函数。传入[onAppHttpProxy](arkts-network-connection-onapphttpproxy-f.md)中的callback对象时，取消对应的订阅；不传入或传入undefined时，取消当前应用注册的全部应用代理回调。默认值：undefined。 |
