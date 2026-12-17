# off

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## off('interfaceStateChange')

```TypeScript
function off(type: 'interfaceStateChange', callback?: Callback<InterfaceStateInfo>): void
```

注销监听以太网卡状态变化的事件。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ethernet-function off(type: 'interfaceStateChange', callback?: Callback<InterfaceStateInfo>): void--><!--Device-ethernet-function off(type: 'interfaceStateChange', callback?: Callback<InterfaceStateInfo>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'interfaceStateChange' | 是 | 取消订阅的事件类型。'interfaceStateChange'：注销监听以太网卡状态变化的事件。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[InterfaceStateInfo](arkts-network-ethernet-interfacestateinfo-i.md)&gt; | 否 | 回调函数。可以指定传入callback取消对应的订阅，也可以不指定callback注销所有订阅。<br>**适用版本：** 11 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission denied. |

**示例**

```TypeScript
import { ethernet } from '@kit.NetworkKit';

ethernet.off('interfaceStateChange');
```
