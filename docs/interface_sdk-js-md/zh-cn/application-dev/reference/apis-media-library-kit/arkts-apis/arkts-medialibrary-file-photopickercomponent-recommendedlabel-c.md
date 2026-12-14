# RecommendedLabel

```TypeScript
export declare class RecommendedLabel
```

搜索推荐页面展示的推荐标签，用户点击后通过[onRecommendedLabelClicked](arkts-medialibrary-file-photopickercomponent-photopickercomponent-s.md#onrecommendedlabelclicked)回调返回给应用。

**起始版本：** 26.1.0

<!--Device-unnamed-export declare class RecommendedLabel--><!--Device-unnamed-export declare class RecommendedLabel-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

## 导入模块

```TypeScript
import { PhotoPickerComponent, PickerController, PickerOptions, DataType, BaseItemInfo, ItemInfo, PhotoBrowserInfo, AnimatorParams, MaxSelected, ItemType, ClickType, PickerOrientation, SelectMode, PickerColorMode, ReminderMode, MaxCountType, PhotoBrowserRange, PhotoBrowserUIElement, ItemsDeletedCallback, ExceedMaxSelectedCallback, CurrentAlbumDeletedCallback, videoPlayStateChangedCallback, MovingPhotoBadgeStateChangedCallback, UpdatablePickerConfigs, SingleLineConfig, BadgeConfig, PreselectedInfo, SaveMode, BadgeType, VideoPlayerState, ItemDisplayRatio, ScrollStopAtStartCallback, ItemClickedNotifyCallback, ScrollStopAtEndCallback, PhotoBrowserChangeStartCallback, PinchGridSwitchedCallback, ErrorCallback, ClickResult, PickerError } from '@kit.MediaLibraryKit';
```

## smartEntity

```TypeScript
smartEntity?: SmartEntity
```

标签关联的智能实体。可通过智能实体[id](arkts-medialibrary-file-photopickercomponent-smartentity-c.md#id)执行关联搜索。

**类型：** [SmartEntity](arkts-medialibrary-file-photopickercomponent-smartentity-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-RecommendedLabel-smartEntity?: SmartEntity--><!--Device-RecommendedLabel-smartEntity?: SmartEntity-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core
