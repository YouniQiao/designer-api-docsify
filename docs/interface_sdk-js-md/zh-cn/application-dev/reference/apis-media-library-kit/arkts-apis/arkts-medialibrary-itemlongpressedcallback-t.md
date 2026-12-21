# ItemLongPressedCallback

```TypeScript
export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void
```

宫格界面长按照片事件的回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void--><!--Device-unnamed-export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| longPressedItemInfo | [BaseItemInfo](arkts-medialibrary-file-photopickercomponent-baseiteminfo-c.md) | 是 | 照片的基本信息。<br>**注意：** <br>返回信息只包含[BaseItemInfo](arkts-medialibrary-file-photopickercomponent-baseiteminfo-c.md)中的URI。 |
