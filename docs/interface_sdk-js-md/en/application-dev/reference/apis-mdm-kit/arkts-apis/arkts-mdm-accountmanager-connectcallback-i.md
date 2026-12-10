# ConnectCallback

```TypeScript
interface ConnectCallback
```

Defines the callback used to receive connection state changes when connecting to an AppServiceExtensionAbility.

**Since:** 26.1.0

<!--Device-accountManager-interface ConnectCallback--><!--Device-accountManager-interface ConnectCallback-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

## Modules to Import

```TypeScript
import { accountManager } from '@kit.MDMKit';
```

## onConnect

```TypeScript
onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void
```

Called when the connection to the AppServiceExtensionAbility is established.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectCallback-onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void--><!--Device-ConnectCallback-onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| elementName | [bundleManager.ElementName](../../apis-ability-kit/arkts-apis/arkts-ability-bundlemanager-elementname-t.md) | Yes | ElementName of the target ability. |
| remote | [rpc.IRemoteObject](../../apis-ipc-kit/arkts-apis/arkts-ipc-rpc-iremoteobject-c.md) | Yes | IRemoteObject instance used for IPC communication with the target ability. |

## onDisconnect

```TypeScript
onDisconnect(elementName: bundleManager.ElementName): void
```

Called when the connection to the AppServiceExtensionAbility is disconnected.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ConnectCallback-onDisconnect(elementName: bundleManager.ElementName): void--><!--Device-ConnectCallback-onDisconnect(elementName: bundleManager.ElementName): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| elementName | [bundleManager.ElementName](../../apis-ability-kit/arkts-apis/arkts-ability-bundlemanager-elementname-t.md) | Yes | ElementName of the target ability. |
