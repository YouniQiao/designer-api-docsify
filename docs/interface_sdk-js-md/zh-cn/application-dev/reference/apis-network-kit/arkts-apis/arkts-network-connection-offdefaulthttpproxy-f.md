# offDefaultHttpProxy

## 导入模块

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## offDefaultHttpProxy

```TypeScript
function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void
```

取消订阅当前应用的默认HTTP代理变化。

> **说明：** 
> 
> 若因权限不足取消失败，原回调仍有效，可在获得权限后重试。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void--><!--Device-connection-function offDefaultHttpProxy(callback?: Callback<HttpProxy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | 否 | 回调函数。传入[onDefaultHttpProxy](arkts-network-connection-ondefaulthttpproxy-f.md)中的callback对象时，取消对应的订阅；不传入或传入undefined时，取消当前应用注册的全部默认代理回调。默认值：undefined。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
