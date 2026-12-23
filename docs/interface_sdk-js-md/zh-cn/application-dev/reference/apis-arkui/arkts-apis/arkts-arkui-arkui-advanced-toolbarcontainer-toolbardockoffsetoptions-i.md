# ToolBarDockOffsetOptions

```TypeScript
export interface ToolBarDockOffsetOptions
```

定义工具栏相对容器四条边的停靠偏移。

**起始版本：** 26.1.0

<!--Device-unnamed-export interface ToolBarDockOffsetOptions--><!--Device-unnamed-export interface ToolBarDockOffsetOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## bottom

```TypeScript
bottom?: LengthMetrics
```

工具栏与容器下边的偏移。<br>默认值：16vp。<br>负值按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarDockOffsetOptions-bottom?: LengthMetrics--><!--Device-ToolBarDockOffsetOptions-bottom?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## left

```TypeScript
left?: LengthMetrics
```

工具栏与容器左边的偏移。<br>默认值：根据容器宽度自适应调整。<br>负值按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarDockOffsetOptions-left?: LengthMetrics--><!--Device-ToolBarDockOffsetOptions-left?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## right

```TypeScript
right?: LengthMetrics
```

工具栏与容器右边的偏移。<br>默认值：根据容器宽度自适应调整。<br>负值按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarDockOffsetOptions-right?: LengthMetrics--><!--Device-ToolBarDockOffsetOptions-right?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## top

```TypeScript
top?: LengthMetrics
```

工具栏与容器上边的偏移。<br>默认值：16vp。<br>负值按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarDockOffsetOptions-top?: LengthMetrics--><!--Device-ToolBarDockOffsetOptions-top?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
