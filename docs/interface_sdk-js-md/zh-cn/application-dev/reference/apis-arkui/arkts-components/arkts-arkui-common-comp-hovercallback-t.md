# HoverCallback

```TypeScript
declare type HoverCallback = (isHover: boolean, event: HoverEvent) => void
```

悬浮事件的回调类型。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-declare type HoverCallback = (isHover: boolean, event: HoverEvent) => void--><!--Device-unnamed-declare type HoverCallback = (isHover: boolean, event: HoverEvent) => void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isHover | boolean | 是 | 是否处于悬浮状态，true 表示处于悬浮状态，false 表示不处于悬浮状态。 |
| event | [HoverEvent](arkts-arkui-common-comp-hoverevent-i.md) | 是 | 鼠标或手写笔悬浮事件对象，用于提供悬浮位置坐标等事件信息。 |
