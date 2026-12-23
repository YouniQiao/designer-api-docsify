# ToolBarDragOffsetCallback

```TypeScript
export declare type ToolBarDragOffsetCallback = (x: number, y: number) => void
```

拖拽位置回调类型。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare type ToolBarDragOffsetCallback = (x: number, y: number) => void--><!--Device-unnamed-export declare type ToolBarDragOffsetCallback = (x: number, y: number) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 悬浮球左上角相对ToolBarContainer内容区左上角的横向坐标，单位为vp。 |
| y | number | 是 | 悬浮球左上角相对ToolBarContainer内容区左上角的纵向坐标，单位为vp。 |
