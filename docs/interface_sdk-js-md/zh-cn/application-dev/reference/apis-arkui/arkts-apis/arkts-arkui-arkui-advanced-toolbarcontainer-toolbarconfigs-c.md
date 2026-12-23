# ToolBarConfigs

```TypeScript
export class ToolBarConfigs
```

定义单个工具栏的完整配置。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export class ToolBarConfigs--><!--Device-unnamed-export class ToolBarConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(params: ToolBarParams)
```

ToolBarConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-constructor(params: ToolBarParams)--><!--Device-ToolBarConfigs-constructor(params: ToolBarParams)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [ToolBarParams](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarparams-i.md) | 是 | 单个工具栏的配置参数。 |

## advancedToolBarModifier

```TypeScript
advancedToolBarModifier: AdvancedToolBarV2Modifier
```

高级工具栏属性，用于设置主轴长度、交叉轴长度、布局方向、工具栏样式和溢出菜单样式。<br>

**类型：** [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-advancedToolBarModifier: AdvancedToolBarV2Modifier--><!--Device-ToolBarConfigs-advancedToolBarModifier: AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## callbacks

```TypeScript
callbacks?: ToolBarCallbacks
```

工具栏回调集合。<br>默认值：undefined，即不注册回调。<br>

**类型：** [ToolBarCallbacks](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcallbacks-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-callbacks?: ToolBarCallbacks--><!--Device-ToolBarConfigs-callbacks?: ToolBarCallbacks-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## controller

```TypeScript
controller?: ToolBarController
```

工具栏控制器，用于命令式切换状态、停靠和查询当前状态。<br>默认值：undefined，即不传入控制器。需要主动控制工具栏时，应传入由开发者持有的控制器实例。

**类型：** [ToolBarController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontroller-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-controller?: ToolBarController--><!--Device-ToolBarConfigs-controller?: ToolBarController-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## floatingConfigs

```TypeScript
floatingConfigs?: ToolBarFloatingConfigs
```

悬浮行为配置，包括拖拽开关、可停靠热区、角热区类型和最小化配置。<br>默认值：undefined，即使用默认悬浮行为。<br>

**类型：** [ToolBarFloatingConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarfloatingconfigs-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-floatingConfigs?: ToolBarFloatingConfigs--><!--Device-ToolBarConfigs-floatingConfigs?: ToolBarFloatingConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## hideController

```TypeScript
hideController?: ToolBarHideController
```

用于控制工具栏显隐的控制器。<br>默认值：undefined，即不控制工具栏显隐。<br>

**类型：** [ToolBarHideController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidecontroller-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-hideController?: ToolBarHideController--><!--Device-ToolBarConfigs-hideController?: ToolBarHideController-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## initialParams

```TypeScript
initialParams: ToolBarInitialParams
```

工具栏初始停靠位置、布局和状态。

**类型：** [ToolBarInitialParams](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarinitialparams-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-initialParams: ToolBarInitialParams--><!--Device-ToolBarConfigs-initialParams: ToolBarInitialParams-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## toolBarList

```TypeScript
toolBarList: AdvancedToolBarV2Item[]
```

工具栏子项列表，子项能力与普通ToolBarV2高级工具栏一致。<br>

**类型：** [AdvancedToolBarV2Item](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2item-c.md)[]

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarConfigs-toolBarList: AdvancedToolBarV2Item[]--><!--Device-ToolBarConfigs-toolBarList: AdvancedToolBarV2Item[]-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
