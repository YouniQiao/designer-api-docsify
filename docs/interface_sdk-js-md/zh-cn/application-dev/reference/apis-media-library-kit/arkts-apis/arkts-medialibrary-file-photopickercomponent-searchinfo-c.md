# SearchInfo

```TypeScript
export declare class SearchInfo
```

搜索信息，用于调用[search](arkts-medialibrary-file-photopickercomponent-pickercontroller-c.md#search)接口执行图片选择器组件搜索。

**起始版本：** 26.1.0

<!--Device-unnamed-export declare class SearchInfo--><!--Device-unnamed-export declare class SearchInfo-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

## 导入模块

```TypeScript
import { PhotoPickerComponent, PickerController, PickerOptions, DataType, BaseItemInfo, ItemInfo, PhotoBrowserInfo, AnimatorParams, MaxSelected, ItemType, ClickType, PickerOrientation, SelectMode, PickerColorMode, ReminderMode, MaxCountType, PhotoBrowserRange, PhotoBrowserUIElement, ItemsDeletedCallback, ExceedMaxSelectedCallback, CurrentAlbumDeletedCallback, videoPlayStateChangedCallback, MovingPhotoBadgeStateChangedCallback, UpdatablePickerConfigs, SingleLineConfig, BadgeConfig, PreselectedInfo, SaveMode, BadgeType, VideoPlayerState, ItemDisplayRatio, ScrollStopAtStartCallback, ItemClickedNotifyCallback, ScrollStopAtEndCallback, PhotoBrowserChangeStartCallback, PinchGridSwitchedCallback, ErrorCallback, ClickResult, PickerError } from '@kit.MediaLibraryKit';
```

## smartEntityIds

```TypeScript
smartEntityIds?: Array<number>
```

智能实体ID列表，ID来源于推荐标签回调[onRecommendedLabelClicked](arkts-medialibrary-file-photopickercomponent-photopickercomponent-s.md#onrecommendedlabelclicked)返回的[SmartEntity#id](arkts-medialibrary-file-photopickercomponent-smartentity-c.md#id)。每个ID仅在当前图片选择器组件会话生命周期内有效。

**类型：** Array&lt;number&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SearchInfo-smartEntityIds?: Array<int>--><!--Device-SearchInfo-smartEntityIds?: Array<int>-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

## text

```TypeScript
text?: string
```

搜索文本。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SearchInfo-text?: string--><!--Device-SearchInfo-text?: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core
