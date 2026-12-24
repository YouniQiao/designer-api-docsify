# ToolBarCallbacks

```TypeScript
export class ToolBarCallbacks
```

定义单个工具栏的回调集合。所有回调均可选，未配置时不影响工具栏的状态切换、拖拽和停靠行为。

**起始版本：** 26.1.0

<!--Device-unnamed-export class ToolBarCallbacks--><!--Device-unnamed-export class ToolBarCallbacks-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## onDock

```TypeScript
onDock?: ToolBarDockCallback
```

停靠位置或布局方向实际变化时触发。回弹、容器尺寸变化引起的位置重校准以及仅展开或最小化形态变化不触发该回调。<br>默认值：undefined，即不注册该回调。

**类型：** [ToolBarDockCallback](arkts-arkui-toolbardockcallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarCallbacks-onDock?: ToolBarDockCallback--><!--Device-ToolBarCallbacks-onDock?: ToolBarDockCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onDrag

```TypeScript
onDrag?: ToolBarDragOffsetCallback
```

拖拽过程中持续触发，用于报告悬浮球当前位置。<br>默认值：undefined，即不注册该回调。

**类型：** [ToolBarDragOffsetCallback](arkts-arkui-toolbardragoffsetcallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarCallbacks-onDrag?: ToolBarDragOffsetCallback--><!--Device-ToolBarCallbacks-onDrag?: ToolBarDragOffsetCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onDragEnd

```TypeScript
onDragEnd?: ToolBarDragStateCallback
```

拖拽会话结束时触发一次。该回调不提供释放坐标，最终停靠结果通过getDockArea()和getDirection()查询。<br>默认值：undefined，即不注册该回调。

**类型：** [ToolBarDragStateCallback](arkts-arkui-toolbardragstatecallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarCallbacks-onDragEnd?: ToolBarDragStateCallback--><!--Device-ToolBarCallbacks-onDragEnd?: ToolBarDragStateCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onDragStart

```TypeScript
onDragStart?: ToolBarDragStateCallback
```

拖拽会话建立时触发一次，先于首次onDrag。<br>默认值：undefined，即不注册该回调。

**类型：** [ToolBarDragStateCallback](arkts-arkui-toolbardragstatecallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarCallbacks-onDragStart?: ToolBarDragStateCallback--><!--Device-ToolBarCallbacks-onDragStart?: ToolBarDragStateCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onStateChange

```TypeScript
onStateChange?: ToolBarStateCallback
```

工具栏逻辑状态成功切换时触发一次。非法或重复命令以及拖拽过程中的临时悬浮球形态不触发该回调。<br>默认值：undefined，即不注册该回调。

**类型：** [ToolBarStateCallback](arkts-arkui-toolbarstatecallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarCallbacks-onStateChange?: ToolBarStateCallback--><!--Device-ToolBarCallbacks-onStateChange?: ToolBarStateCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
