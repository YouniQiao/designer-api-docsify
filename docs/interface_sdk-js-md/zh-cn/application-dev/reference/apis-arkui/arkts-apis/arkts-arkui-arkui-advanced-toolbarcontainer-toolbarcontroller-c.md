# ToolBarController

```TypeScript
export class ToolBarController
```

工具栏控制器。开发者持有控制器实例并传入ToolBarConfigs后，可通过该实例切换状态、设置停靠位置以及查询当前状态和布局方向。不合法的命令会被静默忽略，不触发状态变化回调，也不抛出异常。若控制器未绑定到工具栏，getDockArea()返回DockArea.BOTTOM，getDirection()返回Axis.Horizontal，getState()返回ToolBarState.FLOATING，其余void返回值的方法调用不生效。不支持将同一个ToolBarController绑定到多个工具栏。

**起始版本：** 26.1.0

<!--Device-unnamed-export class ToolBarController--><!--Device-unnamed-export class ToolBarController-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## getDirection

```TypeScript
getDirection(): Axis
```

查询工具栏当前布局方向。未绑定到工具栏时，返回Axis.Horizontal。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-getDirection(): Axis--><!--Device-ToolBarController-getDirection(): Axis-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Axis](arkts-arkui-axis-e.md) | 当前布局方向。 |

## getDockArea

```TypeScript
getDockArea(): DockArea
```

查询工具栏当前停靠位置。未绑定到工具栏时，返回DockArea.BOTTOM。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-getDockArea(): DockArea--><!--Device-ToolBarController-getDockArea(): DockArea-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md) | 当前停靠的边或角。 |

## getState

```TypeScript
getState(): ToolBarState
```

查询工具栏当前状态。未绑定到工具栏时，返回ToolBarState.FLOATING。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-getState(): ToolBarState--><!--Device-ToolBarController-getState(): ToolBarState-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ToolBarState](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarstate-e.md) | 当前工具栏状态。 |

## minimize

```TypeScript
minimize(): void
```

将工具栏切换为MINIMIZED状态并显示悬浮球。仅FLOATING状态下生效；其他状态下调用无效果。边停靠的工具栏最小化后悬浮球沿该边居中，角停靠的工具栏最小化后悬浮球保持在同一角。切换后停靠位置和方向不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-minimize(): void--><!--Device-ToolBarController-minimize(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## pin

```TypeScript
pin(): void
```

将工具栏切换为FIXED状态。FIXED状态下调用无效果；FLOATING或MINIMIZED状态下切换为FIXED状态，并触发一次onStateChange。切换后停靠位置和方向不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-pin(): void--><!--Device-ToolBarController-pin(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## restore

```TypeScript
restore(): void
```

将MINIMIZED状态的工具栏切换为FLOATING状态。仅MINIMIZED状态下生效；其他状态下调用无效果。切换后停靠位置和方向不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-restore(): void--><!--Device-ToolBarController-restore(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## setDock

```TypeScript
setDock(area: DockArea, direction?: Axis): void
```

设置工具栏的停靠位置和布局方向。该命令不受ToolBarFloatingConfigs的dockAreas配置限制。停靠到边时忽略direction，由停靠边确定布局方向；停靠到角且省略direction时保持当前方向。目标位置和方向均未变化时不触发onDock。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-setDock(area: DockArea, direction?: Axis): void--><!--Device-ToolBarController-setDock(area: DockArea, direction?: Axis): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| area | [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md) | 是 | 目标停靠位置。 |
| direction | [Axis](arkts-arkui-axis-e.md) | 否 | 目标布局方向。停靠到角时有效；省略时保持当前方向。 |

## unpin

```TypeScript
unpin(): void
```

取消固定并将工具栏切换为FLOATING状态。仅FIXED状态下生效；FLOATING或MINIMIZED状态下调用无效果。切换后停靠位置和方向不变。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarController-unpin(): void--><!--Device-ToolBarController-unpin(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
