# offAppNetAccessPolicyChange

## 导入模块

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## offAppNetAccessPolicyChange

```TypeScript
function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void
```

注销应用自身联网访问策略发生改变时的回调。取消注册后，当应用的网络访问策略发生变更时，指定的回调将不再被调用。

> **说明：** 
> 
> 若指定callback参数，则仅注销指定的回调。若未指定callback参数，则注销通过[onAppNetAccessPolicyChange()](arkts-network-policy-onappnetaccesspolicychange-f.md)注册的所有回调。
> 如果要注销的回调尚未注册，该操作将被忽略，不会抛出错误。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-policy-function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void--><!--Device-policy-function offAppNetAccessPolicyChange(callback?: Callback<NetAccessPolicy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | 否 | 需要注销的回调。如果未指定该参数，则注销为指定事件类型注册的所有回调。回调类型必须与[onAppNetAccessPolicyChange()](arkts-network-policy-onappnetaccesspolicychange-f.md)中指定的类型一致。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100001](../errorcode-net-connection.md#2100001-非法参数值) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
