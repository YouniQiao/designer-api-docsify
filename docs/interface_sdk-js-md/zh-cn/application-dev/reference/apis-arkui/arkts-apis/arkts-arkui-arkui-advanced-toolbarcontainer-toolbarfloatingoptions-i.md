# ToolBarFloatingOptions

```TypeScript
export interface ToolBarFloatingOptions
```

构建ToolBarFloatingConfigs对象。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface ToolBarFloatingOptions--><!--Device-unnamed-export interface ToolBarFloatingOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## cornerMode

```TypeScript
cornerMode?: DockCornerMode
```

角热区类型。<br>默认值：DockCornerMode.MINIMIZE。

**类型：** [DockCornerMode](arkts-arkui-arkui-advanced-toolbarcontainer-dockcornermode-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingOptions-cornerMode?: DockCornerMode--><!--Device-ToolBarFloatingOptions-cornerMode?: DockCornerMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## dockAreas

```TypeScript
dockAreas?: DockArea[]
```

拖拽释放时允许停靠的热区集合。<br>默认值：DockArea的全部边和角。

**类型：** [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md)[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingOptions-dockAreas?: DockArea[]--><!--Device-ToolBarFloatingOptions-dockAreas?: DockArea[]-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## draggable

```TypeScript
draggable?: boolean
```

是否允许拖拽。true表示允许拖拽；false表示不允许拖拽。<br>默认值：true。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingOptions-draggable?: boolean--><!--Device-ToolBarFloatingOptions-draggable?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## minimizeConfigs

```TypeScript
minimizeConfigs?: ToolBarMinimizeConfigs
```

最小化配置。<br>默认值：undefined，即使用默认最小化配置。

**类型：** [ToolBarMinimizeConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarminimizeconfigs-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingOptions-minimizeConfigs?: ToolBarMinimizeConfigs--><!--Device-ToolBarFloatingOptions-minimizeConfigs?: ToolBarMinimizeConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
