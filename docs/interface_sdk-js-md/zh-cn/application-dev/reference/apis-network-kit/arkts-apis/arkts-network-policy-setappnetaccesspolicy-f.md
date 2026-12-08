# setAppNetAccessPolicy

## 导入模块

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## setAppNetAccessPolicy

```TypeScript
function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>
```

设置本应用的联网策略（是否允许使用Wi-Fi、蜂窝网络上网）。使用Promise异步回调。

> **说明：** 
> 
> - 本策略与用户设置叠加生效：若用户已在设置中禁止本应用使用对应类型的网络，无论本接口如何设置，本应用仍无法使用该网络；仅当用户设置与本接口设置均允许时，应用才可访问该网络。
> - 本策略仅保存在内存中，不会修改用户设置的联网策略，应用进程退出后失效。
> - 本接口设置成功并不代表策略实际生效，实际生效的策略可通过[getAppNetAccessPolicy()](arkts-network-policy-getappnetaccesspolicy-f.md)查询。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-policy-function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>--><!--Device-policy-function setAppNetAccessPolicy(policy: NetAccessPolicy): Promise<void>-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policy | [NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md) | 是 | 待设置的联网策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象。无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
