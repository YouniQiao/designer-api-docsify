# on

## 导入模块

```TypeScript
import { ethernet } from '@kit.NetworkKit';
```

## on('interfaceStateChange')

```TypeScript
function on(type: 'interfaceStateChange', callback: Callback<InterfaceStateInfo>): void
```

注册监听以太网卡状态变化的事件。

该事件在以太网卡接入、移除或链路激活状态变化时触发。注册监听后不会立即收到当前网卡状态的通知，只有状态发生变化时才会触发回调。同一个回调函数重复调用on只会生效一次，不会收到重复通知；如需注册多个监听，请使用不同的回调函数，各回调函数都会收到事件通知。

**起始版本：** 26.1.0

**需要权限：** [ohos.permission.GET_NETWORK_INFO](../../../security/AccessToken/permissions-for-all.md#ohospermissionget_network_info)

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ethernet-function on(type: 'interfaceStateChange', callback: Callback<InterfaceStateInfo>): void--><!--Device-ethernet-function on(type: 'interfaceStateChange', callback: Callback<InterfaceStateInfo>): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Ethernet

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'interfaceStateChange' | 是 | 订阅的事件类型。'interfaceStateChange'：注册监听以太网卡状态变化的事件。 |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[InterfaceStateInfo](arkts-network-ethernet-interfacestateinfo-i.md)&gt; | 是 | 回调函数，返回以太网卡状态信息。<br>**适用版本：** 11 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission denied. |

**示例**

```TypeScript
import { ethernet } from '@kit.NetworkKit';

ethernet.on('interfaceStateChange', (data: object) => {
  console.info('on interfaceSharingStateChange：' + JSON.stringify(data));
});
```
