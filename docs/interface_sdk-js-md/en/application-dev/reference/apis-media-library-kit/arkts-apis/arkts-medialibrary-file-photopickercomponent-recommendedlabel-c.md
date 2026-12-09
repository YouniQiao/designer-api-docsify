# RecommendedLabel

```TypeScript
export declare class RecommendedLabel
```

Recommendation tag displayed on the search recommendation page. After a user clicks the tag, the tag is returned to the application through [onRecommendedLabelClicked](arkts-medialibrary-file-photopickercomponent-photopickercomponent-s.md#onrecommendedlabelclicked) callback.

**Since:** 26.1.0

<!--Device-unnamed-export declare class RecommendedLabel--><!--Device-unnamed-export declare class RecommendedLabel-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## Modules to Import

```TypeScript
import { PhotoPickerComponent, PickerController, PickerOptions, DataType, BaseItemInfo, ItemInfo, PhotoBrowserInfo, AnimatorParams, MaxSelected, ItemType, ClickType, PickerOrientation, SelectMode, PickerColorMode, ReminderMode, MaxCountType, PhotoBrowserRange, PhotoBrowserUIElement, ItemsDeletedCallback, ExceedMaxSelectedCallback, CurrentAlbumDeletedCallback, videoPlayStateChangedCallback, MovingPhotoBadgeStateChangedCallback, UpdatablePickerConfigs, SingleLineConfig, BadgeConfig, PreselectedInfo, SaveMode, BadgeType, VideoPlayerState, ItemDisplayRatio, ScrollStopAtStartCallback, ItemClickedNotifyCallback, ScrollStopAtEndCallback, PhotoBrowserChangeStartCallback, PinchGridSwitchedCallback, ErrorCallback, ClickResult, PickerError } from '@kit.MediaLibraryKit';
```

## smartEntity

```TypeScript
smartEntity?: SmartEntity
```

Intelligent entity associated with a tag. A correlation search can be performed through the intelligent entity [id](arkts-medialibrary-file-photopickercomponent-smartentity-c.md#id).

**Type:** [SmartEntity](arkts-medialibrary-file-photopickercomponent-smartentity-c.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-RecommendedLabel-smartEntity?: SmartEntity--><!--Device-RecommendedLabel-smartEntity?: SmartEntity-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core
