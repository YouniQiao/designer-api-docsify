# onAppNetAccessPolicyChange

## 导入模块

```TypeScript
import { policy } from '@kit.NetworkKit';
```

## onAppNetAccessPolicyChange

```TypeScript
function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void
```

注册应用自身联网访问策略发生改变时的回调。

应用只能监听自身的网络访问权限变更。当用户通过“设置 &gt; 移动网络 &gt; 流量管理 &gt; 应用联网”界面修改联网权限时触发回调通知，返回应用最新的联网访问策略。

> **说明：** 
> 
> - 如果同一个回调被多次注册，则只有最后一次注册生效；如果注册的是不同的回调，则事件发生时所有回调都会被调用。
> - 注册本事件不会立即回调当前联网访问策略，如需获取当前联网策略，请按需调用[getNetAccessPolicy()](arkts-network-policy-getnetaccesspolicy-f.md)或者[getAppNetAccessPolicy()](arkts-network-policy-getappnetaccesspolicy-f.md)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-policy-function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void--><!--Device-policy-function onAppNetAccessPolicyChange(callback: Callback<NetAccessPolicy>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[NetAccessPolicy](arkts-network-policy-netaccesspolicy-i.md)&gt; | 是 | 用于返回结果的回调。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [2100001](../errorcode-net-connection.md#2100001-非法参数值) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
