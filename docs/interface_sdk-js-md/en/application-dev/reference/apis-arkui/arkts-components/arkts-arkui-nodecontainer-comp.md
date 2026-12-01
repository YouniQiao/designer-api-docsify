# NodeContainer

**NodeContainer** is a basic component for mounting custom nodes (such as FrameNode or the root FrameNode obtained from BuilderNode) and dynamically controlling the mounting and unmounting of nodes through NodeController. It is suitable for scenarios where custom nodes need to be dynamically inserted into and removed from the component tree to implement on-demand UI loading and node reuse, which improves page rendering efficiency and reduces node creation overhead. The component does not support appending child nodes. It accepts a NodeController instance and must be used together with **NodeController**.

> **NOTE:** 
> 
> - This component supports mounting only custom nodes, that is, FrameNodes or the root FrameNode obtained from a BuilderNode.
> 
> - Mounting the proxy node of a system component obtained through a query is not supported. For details, see isModifiable.
> 
> - This component does not work with the [attribute modifier](arkts-arkui-common-comp-attributemodifier-i.md).
> 
> - When the node tree under this component is built, the UI instance [UIContext](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md) is used. When the instance is switched, the input parameter of the makeNode callback of the bound NodeController may be **undefined** due to instance mismatch.Therefore, this component does not support cross-instance node reuse.
> 
> - When this component is not destroyed, it does not proactively trigger the unmounting of the mounted node.

## Child Components

Not supported

## NodeContainer

```TypeScript
NodeContainer(controller: import('../api/@ohos.arkui.node').NodeController)
```

Creates a **NodeContainer** component.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-NodeContainerInterface-(controller: import('../api/@ohos.arkui.node').NodeController): NodeContainerAttribute--><!--Device-NodeContainerInterface-(controller: import('../api/@ohos.arkui.node').NodeController): NodeContainerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| controller | import('../api/@ohos.arkui.node').NodeController | Yes | **NodeController** instance used to control the mounting and unmounting of nodes in **NodeContainer**. It represents the lifecycle of the **NodeContainer**. |

## Summary
