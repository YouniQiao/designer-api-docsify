# ToolBarContainerConfigs

```TypeScript
export class ToolBarContainerConfigs
```

定义多个工具栏共享的容器级配置。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export class ToolBarContainerConfigs--><!--Device-unnamed-export class ToolBarContainerConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(options?: ToolBarContainerOptions)
```

ToolBarContainerConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarContainerConfigs-constructor(options?: ToolBarContainerOptions)--><!--Device-ToolBarContainerConfigs-constructor(options?: ToolBarContainerOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ToolBarContainerOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontaineroptions-i.md) | 否 | 容器级配置参数。未传入时使用默认配置。 |

## adaptToHandedness

```TypeScript
adaptToHandedness?: HandednessAdaptationMode
```

跟手模式。<br>默认值：HandednessAdaptationMode.NONE。<br>

**类型：** [HandednessAdaptationMode](arkts-arkui-arkui-advanced-toolbarcontainer-handednessadaptationmode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarContainerConfigs-adaptToHandedness?: HandednessAdaptationMode--><!--Device-ToolBarContainerConfigs-adaptToHandedness?: HandednessAdaptationMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## dockOffset

```TypeScript
dockOffset?: ToolBarDockOffsetOptions
```

工具栏与容器各边之间的停靠偏移。边停靠时使用对应边的偏移，角停靠时分别使用两条邻边的偏移。<br>单位：vp。<br>默认值：undefined，即各边使用默认偏移。<br>

**类型：** [ToolBarDockOffsetOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbardockoffsetoptions-i.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarContainerConfigs-dockOffset?: ToolBarDockOffsetOptions--><!--Device-ToolBarContainerConfigs-dockOffset?: ToolBarDockOffsetOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## gutter

```TypeScript
gutter?: LengthMetrics
```

工具栏之间的避让间隔。<br>单位：vp。<br>默认值：根据容器宽度自适应调整。<br>

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarContainerConfigs-gutter?: LengthMetrics--><!--Device-ToolBarContainerConfigs-gutter?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## safeArea

```TypeScript
safeArea?: ToolBarSafeAreaOptions
```

业务内容的逐边避让策略，用于容器内业务内容与工具栏之间的布局避让。<br>默认值：undefined，即四边均为ToolBarSafeAreaMode.NONE。<br>

**类型：** [ToolBarSafeAreaOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarsafeareaoptions-i.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarContainerConfigs-safeArea?: ToolBarSafeAreaOptions--><!--Device-ToolBarContainerConfigs-safeArea?: ToolBarSafeAreaOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
