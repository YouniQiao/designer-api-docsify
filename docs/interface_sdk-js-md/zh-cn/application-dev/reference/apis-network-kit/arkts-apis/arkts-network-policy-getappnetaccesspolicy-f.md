# getAppNetAccessPolicy

## 导入模块

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## getAppNetAccessPolicy

```TypeScript
function getAppNetAccessPolicy(): Promise<NetAccessPolicy>
```

查询本应用当前实际生效的联网策略（用户设置策略与本应用自设策略的叠加结果）。使用Promise异步回调。

> **说明：** 
> 
> 本接口返回的是应用调用[setAppNetAccessPolicy()](arkts-network-policy-setappnetaccesspolicy-f.md)后的叠加生效的联网策略，
> 而[getNetAccessPolicy()](arkts-network-policy-getnetaccesspolicy-f.md)接口返回的是"设置
> 移动网络
> 流量管理
> 应用联网"界面的开关状态，
> 两者会存在不一致的情况。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-policy-function getAppNetAccessPolicy(): Promise<NetAccessPolicy>--><!--Device-policy-function getAppNetAccessPolicy(): Promise<NetAccessPolicy>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | Promise对象，返回本应用当前实际生效的联网策略。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
