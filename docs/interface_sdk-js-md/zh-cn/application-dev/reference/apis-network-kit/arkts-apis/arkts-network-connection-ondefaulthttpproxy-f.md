# onDefaultHttpProxy

## 导入模块

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## onDefaultHttpProxy

```TypeScript
function onDefaultHttpProxy(callback: Callback<HttpProxy>): void
```

订阅当前默认HTTP代理的变化。应用级代理优先于全局代理，选择规则与[getDefaultHttpProxy](arkts-network-connection-getdefaulthttpproxy-f.md)一致。

> **说明：** 
> 
> - 注册后立即回调当前有效代理；当前没有有效代理时返回空代理。如果注册时暂时无法查询代理，则本次不立即回调。
> - 默认代理的地址、端口、旁路列表中任意一个发生变化时，触发回调。
> - 可同时注册多个不同的回调函数。
> - 回调只提供host、port和exclusionList，不提供代理用户名和密码。
> - 重复注册同一个回调函数时，仅首次注册生效，且不会重复触发注册时的立即回调。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function onDefaultHttpProxy(callback: Callback<HttpProxy>): void--><!--Device-connection-function onDefaultHttpProxy(callback: Callback<HttpProxy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[HttpProxy](arkts-network-connection-httpproxy-i.md)&gt; | 是 | 回调函数，返回当前有效默认代理信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
