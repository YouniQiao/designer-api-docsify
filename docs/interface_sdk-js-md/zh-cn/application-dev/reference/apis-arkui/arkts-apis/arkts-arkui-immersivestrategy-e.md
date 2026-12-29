# ImmersiveStrategy

```TypeScript
declare enum ImmersiveStrategy
```

安全区域的沉浸式策略枚举。

**起始版本：** 26.1.0

<!--Device-unnamed-declare enum ImmersiveStrategy--><!--Device-unnamed-declare enum ImmersiveStrategy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## AVOID_CUTOUT

```TypeScript
AVOID_CUTOUT = 0
```

避让挖孔区域。

> **说明：** 
> 
> 该策略的优先级比module.json5中的avoid_cutout配置项低，
> 如果在module.json5的metadata中配置了avoid_cutout，
> 该配置项的效果会优先生效。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-AVOID_CUTOUT = 0--><!--Device-ImmersiveStrategy-AVOID_CUTOUT = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## AVOID_FLOAT_NAV

```TypeScript
AVOID_FLOAT_NAV = 1
```

避让三键导航栏区域。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-AVOID_FLOAT_NAV = 1--><!--Device-ImmersiveStrategy-AVOID_FLOAT_NAV = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## AVOID_WINDOW_CONTROLS

```TypeScript
AVOID_WINDOW_CONTROLS = 6
```

在自由窗口状态下，通过setWindowDecorVisible接口隐藏窗口标题栏时，设置此策略避让窗口三键，即窗口右上角的窗口最大化/还原、窗口最小化和关闭窗口三个按钮。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-AVOID_WINDOW_CONTROLS = 6--><!--Device-ImmersiveStrategy-AVOID_WINDOW_CONTROLS = 6-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## BIND_SHEET_EXPAND_SAFE_AREA

```TypeScript
BIND_SHEET_EXPAND_SAFE_AREA = 7
```

扩展bindSheet的标题区作为内容区的安全区。

通过[applyDefaultImmersiveStrategy](arkts-arkui-arkui-uicontext-uicontext-c.md#applydefaultimmersivestrategy)应用此策略后，bindSheet的[titleBarHoverMode](../arkts-components/arkts-arkui-common-comp-sheetoptions-i.md#titlebarhovermode)默认为[SAFE_AREA_PADDING](../arkts-components/arkts-arkui-common-comp-sheettitlebarhovermode-e.md#safe_area_padding)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-BIND_SHEET_EXPAND_SAFE_AREA = 7--><!--Device-ImmersiveStrategy-BIND_SHEET_EXPAND_SAFE_AREA = 7-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## GRID_EXPAND_SAFE_AREA

```TypeScript
GRID_EXPAND_SAFE_AREA = 2
```

将Grid组件的裁剪内容扩展至安全区域，若在Grid组件上显式设置了clipContent，则显式设置优先于该配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-GRID_EXPAND_SAFE_AREA = 2--><!--Device-ImmersiveStrategy-GRID_EXPAND_SAFE_AREA = 2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## LIST_EXPAND_SAFE_AREA

```TypeScript
LIST_EXPAND_SAFE_AREA = 3
```

将List组件的裁剪内容扩展至安全区域，若在List组件上显式设置了clipContent，则显式设置优先于该配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-LIST_EXPAND_SAFE_AREA = 3--><!--Device-ImmersiveStrategy-LIST_EXPAND_SAFE_AREA = 3-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## NAVIGATION_EXPAND_SAFE_AREA

```TypeScript
NAVIGATION_EXPAND_SAFE_AREA = 8
```

将Navigation/NavDestination组件的标题栏和工具栏扩展为内容区的安全区域，若在Navigation/NavDestination组件上显式设置了标题栏或工具栏样式，则显式设置优先于该配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-NAVIGATION_EXPAND_SAFE_AREA = 8--><!--Device-ImmersiveStrategy-NAVIGATION_EXPAND_SAFE_AREA = 8-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SCROLL_EXPAND_SAFE_AREA

```TypeScript
SCROLL_EXPAND_SAFE_AREA = 4
```

将Scroll组件的裁剪内容扩展至安全区域，若在Scroll组件上显式设置了clipContent，则显式设置优先于该配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-SCROLL_EXPAND_SAFE_AREA = 4--><!--Device-ImmersiveStrategy-SCROLL_EXPAND_SAFE_AREA = 4-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## TABS_EXPAND_SAFE_AREA

```TypeScript
TABS_EXPAND_SAFE_AREA = 9
```

将Tabs组件的TabBar扩展为内容区的安全区域。通过[applyDefaultImmersiveStrategy](arkts-arkui-arkui-uicontext-uicontext-c.md#applydefaultimmersivestrategy)应用此策略后，未显式设置barOverlap的Tabs默认使用BarOverlapMode.SAFE_AREA_PADDING模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-TABS_EXPAND_SAFE_AREA = 9--><!--Device-ImmersiveStrategy-TABS_EXPAND_SAFE_AREA = 9-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## WATER_FLOW_EXPAND_SAFE_AREA

```TypeScript
WATER_FLOW_EXPAND_SAFE_AREA = 5
```

将WaterFlow组件的裁剪内容扩展至安全区域，若在WaterFlow组件上显式设置了clipContent，则显式设置优先于该配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ImmersiveStrategy-WATER_FLOW_EXPAND_SAFE_AREA = 5--><!--Device-ImmersiveStrategy-WATER_FLOW_EXPAND_SAFE_AREA = 5-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
