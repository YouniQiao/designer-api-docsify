# NodeSensitiveInputCallback

```TypeScript
export declare type NodeSensitiveInputCallback = (info: NodeSensitiveInputInfo, node?: FrameNode) => void
```

定义监听指定节点输入事件的回调类型，用于[onNodeSensitiveInput](arkts-arkui-arkui-uicontext-uiobserver-c-sys.md#onnodesensitiveinput)和[offNodeSensitiveInput](arkts-arkui-arkui-uicontext-uiobserver-c-sys.md#offnodesensitiveinput)接口。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare type NodeSensitiveInputCallback = (info: NodeSensitiveInputInfo, node?: FrameNode) => void--><!--Device-unnamed-export declare type NodeSensitiveInputCallback = (info: NodeSensitiveInputInfo, node?: FrameNode) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [NodeSensitiveInputInfo](arkts-arkui-arkui-uicontext-nodesensitiveinputinfo-i.md) | 是 | 分发到节点的输入事件信息。 |
| node | [FrameNode](arkts-arkui-framenode-c.md) | 否 | 接收输入事件的组件；若组件已释放，则返回null。不设置该参数时，默认值为undefined，表示无需指定接收输入事件的组件。 |
