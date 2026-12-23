# ToolBarInitialParams

```TypeScript
export interface ToolBarInitialParams
```

定义工具栏的初始停靠位置、布局和状态。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface ToolBarInitialParams--><!--Device-unnamed-export interface ToolBarInitialParams-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## direction

```TypeScript
direction?: Axis
```

初始布局方向。停靠到TOP或BOTTOM时为Axis.Horizontal，停靠到LEFT或RIGHT时为Axis.Vertical。<br>默认值：Axis.Horizontal。

**类型：** [Axis](arkts-arkui-axis-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarInitialParams-direction?: Axis--><!--Device-ToolBarInitialParams-direction?: Axis-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## dockArea

```TypeScript
dockArea: DockArea
```

初始停靠位置，支持四条边和四个角。

**类型：** [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarInitialParams-dockArea: DockArea--><!--Device-ToolBarInitialParams-dockArea: DockArea-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## state

```TypeScript
state?: ToolBarState
```

初始状态。<br>默认值：ToolBarState.FLOATING。

**类型：** [ToolBarState](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarstate-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarInitialParams-state?: ToolBarState--><!--Device-ToolBarInitialParams-state?: ToolBarState-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
