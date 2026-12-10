# ConnectCallback

```TypeScript
interface ConnectCallback
```

定义连接AppServiceExtensionAbility时接收连接状态变化的回调。

**起始版本：** 26.1.0

<!--Device-accountManager-interface ConnectCallback--><!--Device-accountManager-interface ConnectCallback-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

## 导入模块

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## onConnect

```TypeScript
onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void
```

当与AppServiceExtensionAbility的连接建立时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectCallback-onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void--><!--Device-ConnectCallback-onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elementName | [bundleManager.ElementName](../../apis-ability-kit/arkts-apis/arkts-ability-bundlemanager-elementname-t.md) | 是 | 目标ability的ElementName。 |
| remote | [rpc.IRemoteObject](../../apis-ipc-kit/arkts-apis/arkts-ipc-rpc-iremoteobject-c.md) | 是 | 用于与目标ability进行IPC通信的IRemoteObject实例。 |

## onDisconnect

```TypeScript
onDisconnect(elementName: bundleManager.ElementName): void
```

当与AppServiceExtensionAbility的连接断开时调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ConnectCallback-onDisconnect(elementName: bundleManager.ElementName): void--><!--Device-ConnectCallback-onDisconnect(elementName: bundleManager.ElementName): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elementName | [bundleManager.ElementName](../../apis-ability-kit/arkts-apis/arkts-ability-bundlemanager-elementname-t.md) | 是 | 目标ability的ElementName。 |
