# NodeIdentity

```TypeScript
export declare type NodeIdentity = string | number
```

组件标识。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare type NodeIdentity = string | number--><!--Device-unnamed-export declare type NodeIdentity = string | number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| string |  |
| number | 系统分配的节点唯一标识UniqueID，可通过[getUniqueId](arkts-arkui-framenode-c.md#getuniqueid)获取。 |
