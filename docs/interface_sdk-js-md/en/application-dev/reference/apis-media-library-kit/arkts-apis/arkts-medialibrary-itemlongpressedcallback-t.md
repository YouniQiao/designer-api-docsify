# ItemLongPressedCallback

```TypeScript
export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void
```

Callback of the long press event on the grid screen.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-unnamed-export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void--><!--Device-unnamed-export type ItemLongPressedCallback = (longPressedItemInfo: BaseItemInfo) => void-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| longPressedItemInfo | [BaseItemInfo](arkts-medialibrary-file-photopickercomponent-baseiteminfo-c.md) | Yes | Basic information about the photo. <br>**Note: * * <br>The returned information contains only the URI in [BaseItemInfo](arkts-medialibrary-file-photopickercomponent-baseiteminfo-c.md). |
