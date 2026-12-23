# @ohos.arkui.advanced.ToolBarContainer

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ToolBarCallbacks](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcallbacks-c.md) | 定义单个工具栏的回调集合。所有回调均可选，未配置时不影响工具栏的状态切换、拖拽和停靠行为。 |
| [ToolBarConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarconfigs-c.md) | 定义单个工具栏的完整配置。 |
| [ToolBarContainerConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontainerconfigs-c.md) | 定义多个工具栏共享的容器级配置。 |
| [ToolBarController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontroller-c.md) | 工具栏控制器。开发者持有控制器实例并传入ToolBarConfigs后，可通过该实例切换状态、设置停靠位置以及查询当前状态和布局方向。不合法的命令会被静默忽略，不触发状态变化回调，也不抛出异常。若控制器未绑定到工具栏，getDockArea()返回DockArea.BOTTOM，getDirection()返回Axis.Horizontal，getState()返回ToolBarState.FLOATING，其余void返回值的方法调用不生效。不支持将同一个ToolBarController绑定到多个工具栏。 |
| [ToolBarFloatingConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarfloatingconfigs-c.md) | 定义工具栏的悬浮行为。 |
| [ToolBarHideController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidecontroller-c.md) | 工具栏显隐控制器。 |
| [ToolBarMinimizeConfigs](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarminimizeconfigs-c.md) | 定义最小化悬浮球的文本、图标、自定义内容和尺寸。 |
| [ToolBarScrollController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarscrollcontroller-c.md) | 跟随滚动事件控制工具栏显隐的控制器。 |

### 结构体

| 名称 | 说明 |
| --- | --- |
| [ToolBarContainer](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontainer-s.md) | ToolBarContainer组件，用于承载一个或多个浮动工具栏，支持停靠、安全区避让和跟手。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ToolBarContainerOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarcontaineroptions-i.md) | 构建ToolBarContainerConfigs对象。 |
| [ToolBarDockOffsetOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbardockoffsetoptions-i.md) | 定义工具栏相对容器四条边的停靠偏移。 |
| [ToolBarFloatingOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarfloatingoptions-i.md) | 构建ToolBarFloatingConfigs对象。 |
| [ToolBarInitialParams](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarinitialparams-i.md) | 定义工具栏的初始停靠位置、布局和状态。 |
| [ToolBarMinimizeOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarminimizeoptions-i.md) | 构建ToolBarMinimizeConfigs对象。 |
| [ToolBarParams](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarparams-i.md) | 构建ToolBarConfigs对象。 |
| [ToolBarSafeAreaOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarsafeareaoptions-i.md) | 定义业务内容在容器四条边上的避让策略。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [ToolBarDockCallback](arkts-arkui-toolbardockcallback-t.md) | 工具栏停靠变化回调类型。 |
| [ToolBarDragOffsetCallback](arkts-arkui-toolbardragoffsetcallback-t.md) | 拖拽位置回调类型。 |
| [ToolBarDragStateCallback](arkts-arkui-toolbardragstatecallback-t.md) | 拖拽开始或结束回调类型。 |
| [ToolBarStateCallback](arkts-arkui-toolbarstatecallback-t.md) | 工具栏状态变化回调类型。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DockArea](arkts-arkui-arkui-advanced-toolbarcontainer-dockarea-e.md) | 工具栏停靠位置枚举。 |
| [DockCornerMode](arkts-arkui-arkui-advanced-toolbarcontainer-dockcornermode-e.md) | 角热区类型枚举。 |
| [HandednessAdaptationMode](arkts-arkui-arkui-advanced-toolbarcontainer-handednessadaptationmode-e.md) | 跟手模式枚举。适配仅在容器宽度大于600vp、容器内只有一个工具栏且工具栏不处于FIXED状态时生效，与ToolBarFloatingConfigs中的draggable是否开启无关。垂直停靠在左右侧时，工具栏根据操作手调整到对应侧；水平停靠时，工具栏调整到操作手对应边的相邻角。 |
| [ToolBarHideMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidemode-e.md) | 工具栏滚动隐藏模式，用于配置ToolBarScrollController在滚动时隐藏或显示工具栏的行为。 |
| [ToolBarSafeAreaMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarsafeareamode-e.md) | 业务内容避让策略枚举。效果请参考示例2。 |
| [ToolBarState](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarstate-e.md) | 工具栏状态枚举。 |
