# ToolBarFloatingConfigs

```TypeScript
export class ToolBarFloatingConfigs
```

定义工具栏的悬浮行为。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export class ToolBarFloatingConfigs--><!--Device-unnamed-export class ToolBarFloatingConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(options?: ToolBarFloatingOptions)
```

ToolBarFloatingConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingConfigs-constructor(options?: ToolBarFloatingOptions)--><!--Device-ToolBarFloatingConfigs-constructor(options?: ToolBarFloatingOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ToolBarFloatingOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarfloatingoptions-i.md) | 否 | 悬浮行为配置。未传入时使用默认配置。 |

## cornerMode

```TypeScript
cornerMode?: DockCornerMode
```

角热区类型。<br>默认值：DockCornerMode.MINIMIZE。<br>

**类型：** [DockCornerMode](arkts-arkui-arkui-advanced-toolbarcontainer-dockcornermode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingConfigs-cornerMode?: DockCornerMode--><!--Device-ToolBarFloatingConfigs-cornerMode?: DockCornerMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## dockAreas

```TypeScript
dockAreas?: DockArea[]
```

拖拽释放时允许停靠的热区集合。该配置不影响setDock命令。<br>默认值：DockArea的全部边和角。<br>

**类型：** [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md)[]

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingConfigs-dockAreas?: DockArea[]--><!--Device-ToolBarFloatingConfigs-dockAreas?: DockArea[]-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## draggable

```TypeScript
draggable?: boolean
```

是否允许拖拽。true表示允许FLOATING和MINIMIZED状态的工具栏拖拽；false表示忽略拖拽手势，且不触发拖拽回调。<br>默认值：true。<br>当工具栏数量大于2时，仅拖拽手势不生效，停靠、避让等其余能力不受影响。<br>

**类型：** boolean

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingConfigs-draggable?: boolean--><!--Device-ToolBarFloatingConfigs-draggable?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## minimizeConfigs

```TypeScript
minimizeConfigs?: ToolBarMinimizeConfigs
```

最小化配置。<br>默认值：undefined，即使用默认最小化配置。<br>

**类型：** [ToolBarMinimizeConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarminimizeconfigs-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarFloatingConfigs-minimizeConfigs?: ToolBarMinimizeConfigs--><!--Device-ToolBarFloatingConfigs-minimizeConfigs?: ToolBarMinimizeConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
