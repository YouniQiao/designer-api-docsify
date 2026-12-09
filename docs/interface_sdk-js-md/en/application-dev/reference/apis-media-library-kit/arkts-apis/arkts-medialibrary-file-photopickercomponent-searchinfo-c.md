# SearchInfo

```TypeScript
export declare class SearchInfo
```

Search information, which is used to invoke the [search](arkts-medialibrary-file-photopickercomponent-pickercontroller-c.md#search) interface to search for the image selector component.

**Since:** 26.1.0

<!--Device-unnamed-export declare class SearchInfo--><!--Device-unnamed-export declare class SearchInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## Modules to Import

```TypeScript
import { PhotoPickerComponent, PickerController, PickerOptions, DataType, BaseItemInfo, ItemInfo, PhotoBrowserInfo, AnimatorParams, MaxSelected, ItemType, ClickType, PickerOrientation, SelectMode, PickerColorMode, ReminderMode, MaxCountType, PhotoBrowserRange, PhotoBrowserUIElement, ItemsDeletedCallback, ExceedMaxSelectedCallback, CurrentAlbumDeletedCallback, videoPlayStateChangedCallback, MovingPhotoBadgeStateChangedCallback, UpdatablePickerConfigs, SingleLineConfig, BadgeConfig, PreselectedInfo, SaveMode, BadgeType, VideoPlayerState, ItemDisplayRatio, ScrollStopAtStartCallback, ItemClickedNotifyCallback, ScrollStopAtEndCallback, PhotoBrowserChangeStartCallback, PinchGridSwitchedCallback, ErrorCallback, ClickResult, PickerError } from '@kit.MediaLibraryKit';
```

## smartEntityIds

```TypeScript
smartEntityIds?: Array<number>
```

Intelligent entity ID list. The ID comes from [SmartEntity#id](arkts-medialibrary-file-photopickercomponent-smartentity-c.md#id) returned by the recommendation tag callback [onRecommendedLabelClicked](arkts-medialibrary-file-photopickercomponent-photopickercomponent-s.md#onrecommendedlabelclicked). Each ID is valid only for the life of the current picture selector component session.

**Type:** Array&lt;number&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SearchInfo-smartEntityIds?: Array<int>--><!--Device-SearchInfo-smartEntityIds?: Array<int>-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## text

```TypeScript
text?: string
```

Search for text.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SearchInfo-text?: string--><!--Device-SearchInfo-text?: string-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core
