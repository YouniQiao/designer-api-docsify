# ToolBarMinimizeConfigs

```TypeScript
export class ToolBarMinimizeConfigs
```

定义最小化悬浮球的文本、图标、自定义内容和尺寸。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export class ToolBarMinimizeConfigs--><!--Device-unnamed-export class ToolBarMinimizeConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(options?: ToolBarMinimizeOptions)
```

ToolBarMinimizeConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-constructor(options?: ToolBarMinimizeOptions)--><!--Device-ToolBarMinimizeConfigs-constructor(options?: ToolBarMinimizeOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ToolBarMinimizeOptions](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarminimizeoptions-i.md) | 否 | 最小化配置。未传入时使用默认配置。 |

## builder

```TypeScript
builder?: CustomBuilder
```

悬浮球自定义内容构造器。配置后icon和text不生效。<br>默认值：undefined，即不使用自定义内容。<br>

**类型：** [CustomBuilder](../arkts-components/arkts-arkui-common-comp-custombuilder-t.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-builder?: CustomBuilder--><!--Device-ToolBarMinimizeConfigs-builder?: CustomBuilder-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## buoySize

```TypeScript
buoySize?: LengthMetrics
```

最小化悬浮球的直径。<br>单位：vp。<br>默认值：undefined，取工具栏的交叉轴长度。<br>异常值按默认值处理。<br>

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-buoySize?: LengthMetrics--><!--Device-ToolBarMinimizeConfigs-buoySize?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## icon

```TypeScript
icon?: ResourceStr | SymbolGlyphModifier
```

悬浮球图标。builder未配置时生效；未配置时，优先使用当前组首个激活态子项的图标，无激活态子项时使用当前组首个非激活态子项的图标。<br>默认值：undefined。<br>

**类型：** [ResourceStr](arkts-arkui-resourcestr-t.md) &#124; [SymbolGlyphModifier](../../apis-default/arkts-apis/arkts-default-arkui-modifier.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-icon?: ResourceStr | SymbolGlyphModifier--><!--Device-ToolBarMinimizeConfigs-icon?: ResourceStr | SymbolGlyphModifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## iconColor

```TypeScript
iconColor?: ColorMetrics
```

悬浮球图标颜色。<br>默认值：undefined，使用$r('sys.color.icon_primary')。<br>仅在配置了minimizeConfigs的自定义内容时生效。<br>异常值按默认值处理。<br>

**类型：** [ColorMetrics](arkts-arkui-graphics-colormetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-iconColor?: ColorMetrics--><!--Device-ToolBarMinimizeConfigs-iconColor?: ColorMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## iconSize

```TypeScript
iconSize?: LengthMetrics
```

图标尺寸。<br>单位：vp。<br>默认值：undefined，取对应工具栏上图标的尺寸。<br>异常值按默认值处理。<br>

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-iconSize?: LengthMetrics--><!--Device-ToolBarMinimizeConfigs-iconSize?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## text

```TypeScript
text?: ResourceStr
```

悬浮球文本。builder未配置时生效。<br>默认值：undefined。当悬浮球图标来源于工具栏子项时，显示该子项的文本；否则不显示文本。<br>仅在配置了minimizeConfigs的自定义内容时生效。<br>异常值按默认值处理。<br>

**类型：** [ResourceStr](arkts-arkui-resourcestr-t.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-text?: ResourceStr--><!--Device-ToolBarMinimizeConfigs-text?: ResourceStr-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## textColor

```TypeScript
textColor?: ColorMetrics
```

悬浮球文本颜色。<br>默认值：undefined，使用$r('sys.color.font_primary')。<br>仅在配置了minimizeConfigs的自定义内容时生效。<br>异常值按默认值处理。<br>

**类型：** [ColorMetrics](arkts-arkui-graphics-colormetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarMinimizeConfigs-textColor?: ColorMetrics--><!--Device-ToolBarMinimizeConfigs-textColor?: ColorMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
