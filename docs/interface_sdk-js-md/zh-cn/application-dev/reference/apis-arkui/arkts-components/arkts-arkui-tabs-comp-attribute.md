# Tabs属性/事件

```TypeScript
declare class TabsAttribute extends CommonMethod<TabsAttribute>
```

除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性：

除支持[通用事件](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下事件：

**继承/实现关系：** TabsAttribute extends CommonMethod&lt;TabsAttribute&gt;

**起始版本：** 7

<!--Device-unnamed-declare class TabsAttribute extends CommonMethod<TabsAttribute>--><!--Device-unnamed-declare class TabsAttribute extends CommonMethod<TabsAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## animationCurve

```TypeScript
animationCurve(curve: Curve | ICurve)
```

设置Tabs翻页动画曲线。常用曲线参考Curve，也可以通过[插值计算](../arkts-apis/arkts-arkui-curves.md)模块提供的接口创建自定义的插值曲线对象。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-animationCurve(curve: Curve | ICurve): TabsAttribute--><!--Device-TabsAttribute-animationCurve(curve: Curve | ICurve): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| curve | Curve &#124; [ICurve](arkts-arkui-common-comp-icurve-i.md) | 是 | Tabs翻页的动画曲线。<br>默认值：<br>滑动TabContent翻页时，默认值为interpolatingSpring(-1, 1, 228, 30)。<br>点击TabBar页签和调用TabsController的changeIndex接口翻页时，默认值为cubicBezierCurve(0.2, 0.0, 0.1, 1.0)。<br>设置自定义动画曲线时，滑动翻页和点击页签、调用changeIndex翻页都使用设置的动画曲线。 |

## animationDuration

```TypeScript
animationDuration(value: number)
```

设置Tabs翻页动画时长。

animationCurve不设置时，由于滑动TabContent翻页动画曲线interpolatingSpring(-1, 1, 228, 30)时长只受曲线自身参数影响，animationDuration只能控制点击TabBar页签和调用TabsController的changeIndex接口切换TabContent的动画时长。

不受animationDuration控制的曲线可以查阅[插值计算](../arkts-apis/arkts-arkui-curves.md)模块，比如[springMotion](../arkts-apis/arkts-arkui-curves-springmotion-f.md)、[responsiveSpringMotion](../arkts-apis/arkts-arkui-curves-responsivespringmotion-f.md)和[interpolatingSpring](../arkts-apis/arkts-arkui-curves-interpolatingspring-f.md)类型的曲线。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-animationDuration(value: number): TabsAttribute--><!--Device-TabsAttribute-animationDuration(value: number): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | Tabs翻页的动画时长。<br>默认值：<br>API version 10及以前，不设置该属性或设置为null时，默认值为0，即Tabs翻页无动画。设置为小于0或undefined时，默认值为300。<br>API version 11及以后，不设置该属性或设置为异常值，且设置TabBar为BottomTabBarStyle样式时，默认值为0。设置TabBar为其他样式时，默认值为300。<br>单位：ms<br>取值范围：[0, +∞) |

## animationMode

```TypeScript
animationMode(mode: Optional<AnimationMode>)
```

设置点击TabBar页签或调用TabsController的changeIndex接口时切换TabContent的动画形式。

> **说明：** 

> 此属性不支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-animationMode(mode: Optional<AnimationMode>): TabsAttribute--><!--Device-TabsAttribute-animationMode(mode: Optional<AnimationMode>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[AnimationMode](arkts-arkui-tabs-comp-animationmode-e.md)&gt; | 是 | 点击TabBar页签或调用TabsController的changeIndex接口时切换TabContent的动画形式。<br>默认值：AnimationMode.CONTENT_FIRST，表示在点击TabBar页签或调用TabsController的changeIndex接口切换TabContent时，先加载目标页内容，再开始切换动画。 |

## barBackgroundBlurStyle

```TypeScript
barBackgroundBlurStyle(value: BlurStyle)
```

设置TabBar的背景模糊材质。适用于需要为TabBar添加模糊背景效果的场景。

> **说明：** 

> 从API version 12开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barBackgroundBlurStyle(value: BlurStyle): TabsAttribute--><!--Device-TabsAttribute-barBackgroundBlurStyle(value: BlurStyle): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BlurStyle](arkts-arkui-common-comp-blurstyle-e.md) | 是 | TabBar的背景模糊材质。<br>默认值：BlurStyle.NONE |

## barBackgroundBlurStyle

```TypeScript
barBackgroundBlurStyle(style: BlurStyle, options: BackgroundBlurStyleOptions)
```

设置TabBar背景模糊能力，通过枚举值封装不同的模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barBackgroundBlurStyle(style: BlurStyle, options: BackgroundBlurStyleOptions): TabsAttribute--><!--Device-TabsAttribute-barBackgroundBlurStyle(style: BlurStyle, options: BackgroundBlurStyleOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [BlurStyle](arkts-arkui-common-comp-blurstyle-e.md) | 是 | 背景模糊样式。模糊样式中封装了模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度五个参数。 |
| options | [BackgroundBlurStyleOptions](arkts-arkui-common-comp-backgroundblurstyleoptions-i.md) | 是 | 背景模糊选项，用于自定义模糊效果。 |

## barBackgroundColor

```TypeScript
barBackgroundColor(value: ResourceColor)
```

设置TabBar的背景颜色。该接口也可以设置Tabs侧边页签栏的背景颜色，具体情况请参考sidebarBackgroundColor接口的说明。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barBackgroundColor(value: ResourceColor): TabsAttribute--><!--Device-TabsAttribute-barBackgroundColor(value: ResourceColor): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md) | 是 | TabBar的背景颜色。<br>**说明：** <br>建议配合[fadingEdge](#fadingedge)属性一起使用，以避免页签末端显示白色渐隐效果。<br>默认值：Color.Transparent，透明 |

## barBackgroundEffect

```TypeScript
barBackgroundEffect(options: BackgroundEffectOptions)
```

设置TabBar背景属性，包含背景模糊半径，亮度，饱和度，颜色等参数。适用于需要精细化控制TabBar背景视觉效果的场景。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barBackgroundEffect(options: BackgroundEffectOptions): TabsAttribute--><!--Device-TabsAttribute-barBackgroundEffect(options: BackgroundEffectOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [BackgroundEffectOptions](arkts-arkui-common-comp-backgroundeffectoptions-i.md) | 是 | 设置TabBar背景属性包括：模糊半径，亮度，饱和度，颜色等。 |

## barDisplayModeBreakpoint

```TypeScript
barDisplayModeBreakpoint(style: Optional<TabsBreakpointType<TabBarDisplayMode>>)
```

设置不同Tabs容器断点下页签栏的显示模式，仅当barStyle属性设置为TabBarStyle.SIDEBAR_ADAPTABLE时生效。未通过该接口设置时，显示模式默认值为：{ sm: TabBarDisplayMode.BOTTOM_TABBAR, md: TabBarDisplayMode.BOTTOM_TABBAR, lg: TabBarDisplayMode.SIDEBAR }。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barDisplayModeBreakpoint(style: Optional<TabsBreakpointType<TabBarDisplayMode>>): TabsAttribute--><!--Device-TabsAttribute-barDisplayModeBreakpoint(style: Optional<TabsBreakpointType<TabBarDisplayMode>>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TabsBreakpointType](arkts-arkui-tabs-comp-tabsbreakpointtype-i.md)&lt;[TabBarDisplayMode](arkts-arkui-tabs-comp-tabbardisplaymode-e.md)&gt;&gt; | 是 | 不同Tabs容器断点下页签栏的显示模式。<br>设置undefined时，恢复默认显示模式。 |

## barFloatingStyle

```TypeScript
barFloatingStyle(style: Optional<FloatingTabBarStyle>)
```

为页签栏启用浮动样式。

底部悬浮栏生效需同时满足以下条件：barOverlap设置为true、vertical设置为false、barPosition设置为End。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barFloatingStyle(style: Optional<FloatingTabBarStyle>): TabsAttribute--><!--Device-TabsAttribute-barFloatingStyle(style: Optional<FloatingTabBarStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[FloatingTabBarStyle](arkts-arkui-tabs-comp-floatingtabbarstyle-i.md)&gt; | 是 | TabBar的悬浮样式配置。<br>设置undefined时，取消悬浮样式，恢复默认样式。 |

## barGridAlign

```TypeScript
barGridAlign(value: BarGridColumnOptions)
```

以栅格化方式设置TabBar的可见区域。具体参见BarGridColumnOptions对象。仅水平模式下有效，[不适用于XS、XL和XXL设备](../../../ui/arkts-layout-development-grid-layout.md#栅格容器断点)。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barGridAlign(value: BarGridColumnOptions): TabsAttribute--><!--Device-TabsAttribute-barGridAlign(value: BarGridColumnOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarGridColumnOptions](arkts-arkui-tabs-comp-bargridcolumnoptions-i.md) | 是 | 以栅格化方式设置TabBar的可见区域。 |

## barHeight

```TypeScript
barHeight(value: Length)
```

设置TabBar的高度值。横向Tabs可以设置height为'auto'，让TabBar自适应子组件高度。height设置为小于0或大于Tabs高度值时，按默认值显示。设置为负值或undefined时按默认值处理。

API version 14之前的版本，若设置barHeight为固定值后，TabBar无法扩展底部安全区。从API version 14开始支持配合[safeAreaPadding](arkts-arkui-common-comp-commonmethod-c.md#safeareapadding)属性，当safeAreaPadding不设置bottom或者bottom设置为0时，可以实现扩展安全区。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barHeight(value: Length): TabsAttribute--><!--Device-TabsAttribute-barHeight(value: Length): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | Height of the tab bar.<br>Default value:<br>If no style is set or **CustomBuilder** is used to set a custom style for the **TabBar**, and **vertical** is set to **false**, the default value is 56 vp.<br>If no style is set or **CustomBuilder** is used to set a custom style for the **TabBar**, and **vertical** is set to **true**, the default value is the height of the **Tabs** component.<br>If [SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md) is set, and the **vertical** attribute is **false**, the default value is 56 vp.<br>If **SubTabBarStyle** is set, and the **vertical** attribute is **true**, the default value is the height of the **Tabs** component.<br>If [BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md) is set, and the **vertical** attribute is **true**, the default value is the height of the **Tabs** component.<br>If **BottomTabBarStyle** is set, and the **vertical** attribute is **false**, the default value is 56 vp in versions earlier than API version 12 and 48 vp since API version 12.<br>**适用版本：** 7 |
| value | [Length](../arkts-apis/arkts-arkui-length-t.md) | 是 | TabBar的高度值。<br>默认值：<br>未设置样式或者通过CustomBuilder设置自定义样式的TabBar且vertical属性为false时，默认值为56vp。<br>未设置样式或者通过CustomBuilder设置自定义样式的TabBar且vertical属性为true时，默认值为Tabs的高度。<br>设置[SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md)样式且vertical属性为false时，默认值为56vp。<br>设置SubTabBarStyle样式且vertical属性为true时，默认值为Tabs的高度。<br>设置[BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md)样式且vertical属性为true时，默认值为Tabs的高度。<br>设置BottomTabBarStyle样式且vertical属性为false时，默认值为56vp，从API version 12开始，默认值变更为48vp。<br>**适用版本：** 8 |

## barHeight

```TypeScript
barHeight(height: Length, noMinHeightLimit: boolean)
```

设置TabBar的高度值。横向Tabs可以设置height为'auto'，让TabBar自适应子组件高度，并通过设置noMinHeightLimit为true让自适应高度可以小于TabBar默认高度。height设置为小于0或大于Tabs高度值时，按默认值显示。

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barHeight(height: Length, noMinHeightLimit: boolean): TabsAttribute--><!--Device-TabsAttribute-barHeight(height: Length, noMinHeightLimit: boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| height | [Length](../arkts-apis/arkts-arkui-length-t.md) | 是 | TabBar的高度值。<br>默认值：<br>未设置样式或者通过CustomBuilder设置自定义样式的TabBar且vertical属性为false时，默认值为56 vp。<br>未设置样式或者通过CustomBuilder设置自定义样式的TabBar且vertical属性为true时，默认值为Tabs的高度。<br>设置[SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md)样式且vertical属性为false时，默认值为56vp。<br>设置SubTabBarStyle样式且vertical属性为true时，默认值为Tabs的高度。<br>设置[BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md)样式且vertical属性为true时，默认值为Tabs的高度。<br>设置BottomTabBarStyle样式且vertical属性为false时，默认值为48vp。 |
| noMinHeightLimit | boolean | 是 | height设置为'auto'时，设置是否取消TabBar的最小高度限制。默认值为false。<br>**说明：** <br>值为true表示取消TabBar的最小高度限制，即TabBar的高度值可以小于默认值。<br>值为false表示限制TabBar的最小高度，即TabBar的最小高度值等于默认值。 |

## barMode

```TypeScript
barMode(value: BarMode.Fixed)
```

设置TabBar布局模式为BarMode.Fixed。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barMode(value: BarMode.Fixed): TabsAttribute--><!--Device-TabsAttribute-barMode(value: BarMode.Fixed): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarMode.Fixed](arkts-arkui-tabs-comp-barmode-e.md) | 是 | 所有TabBar会平均分配barWidth宽度（纵向时平均分配barHeight高度）。 |

## barMode

```TypeScript
barMode(value: BarMode.Scrollable, options: ScrollableBarModeOptions)
```

设置TabBar布局模式为BarMode.Scrollable。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barMode(value: BarMode.Scrollable, options: ScrollableBarModeOptions): TabsAttribute--><!--Device-TabsAttribute-barMode(value: BarMode.Scrollable, options: ScrollableBarModeOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarMode.Scrollable](arkts-arkui-tabs-comp-barmode-e.md) | 是 | 所有TabBar都使用实际布局宽度，超过总宽度（横向Tabs的barWidth，纵向Tabs的barHeight）后可滑动。 |
| options | [ScrollableBarModeOptions](arkts-arkui-tabs-comp-scrollablebarmodeoptions-i.md) | 是 | Scrollable模式下的TabBar的布局样式。<br>**说明：** <br>仅水平模式下有效。 |

## barMode

```TypeScript
barMode(value: BarMode, options?: ScrollableBarModeOptions)
```

设置TabBar布局模式。Fixed模式适用于页签数量固定且较少的场景；Scrollable模式适用于页签数量较多或文本长度不固定的场景。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barMode(value: BarMode, options?: ScrollableBarModeOptions): TabsAttribute--><!--Device-TabsAttribute-barMode(value: BarMode, options?: ScrollableBarModeOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarMode](arkts-arkui-tabs-comp-barmode-e.md) | 是 | 布局模式。<br>默认值：BarMode.Fixed |
| options | [ScrollableBarModeOptions](arkts-arkui-tabs-comp-scrollablebarmodeoptions-i.md) | 否 | Scrollable模式下的TabBar的布局样式。<br>**说明：** <br>仅Scrollable且水平模式下有效。<br>**适用版本：** 10 |

## barOverlap

```TypeScript
barOverlap(value: boolean)
```

设置TabBar是否背后变模糊并叠加在TabContent之上。适用于需要沉浸式UI效果的场景。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barOverlap(value: boolean): TabsAttribute--><!--Device-TabsAttribute-barOverlap(value: boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | TabBar是否背后变模糊并叠加在TabContent之上。当barOverlap设置为true时，TabBar背后变模糊并叠加在TabContent之上，并且TabBar默认模糊材质的BlurStyle值修改为'BlurStyle.COMPONENT_THICK'。当barOverlap设置为false时，无模糊和叠加效果。<br>默认值：false |

## barOverlap

```TypeScript
barOverlap(value: BarOverlapMode | boolean)
```

设置TabBar与TabContent的重叠模式。未通过该接口设置时，默认为false。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barOverlap(value: BarOverlapMode | boolean): TabsAttribute--><!--Device-TabsAttribute-barOverlap(value: BarOverlapMode | boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarOverlapMode](arkts-arkui-tabs-comp-baroverlapmode-e.md) &#124; boolean | 是 | TabBar与TabContent的重叠模式。 |

## barPosition

```TypeScript
barPosition(value: BarPosition)
```

设置Tabs的页签位置。

**起始版本：** 9

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barPosition(value: BarPosition): TabsAttribute--><!--Device-TabsAttribute-barPosition(value: BarPosition): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarPosition](arkts-arkui-tabs-comp-barposition-e.md) | 是 | 设置Tabs的页签位置。页签的具体位置受vertical属性影响：vertical为true时Start位于左侧、End位于右侧；vertical为false时Start位于顶部、End位于底部。默认值：垂直Tabs为BarPosition.End，非垂直Tabs为BarPosition.Start |

## barStyle

```TypeScript
barStyle(style: Optional<TabBarStyle>)
```

设置tab bar的显示样式。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barStyle(style: Optional<TabBarStyle>): TabsAttribute--><!--Device-TabsAttribute-barStyle(style: Optional<TabBarStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TabBarStyle](arkts-arkui-tabs-comp-tabbarstyle-e.md)&gt; | 是 | 标签栏显示样式.BOTTOM**。 |

## barWidth

```TypeScript
barWidth(value: Length)
```

设置TabBar的宽度值。设置为小于0或大于Tabs宽度值时，按默认值显示。设置为负值或undefined时按默认值处理。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-barWidth(value: Length): TabsAttribute--><!--Device-TabsAttribute-barWidth(value: Length): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | Width of the tab bar.<br>Default value:<br>If the tab bar has the **vertical** attribute set to **false** and does not have [SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md) or [BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md) specified, the default value is the width of the **Tabs** component.<br>If neither **SubTabBarStyle** nor **BottomTabBarStyle** is set, and the **vertical** attribute is **true**, the default value is 56 vp.<br>If **SubTabBarStyle** is set, and the **vertical** attribute is **false**, the default value is the width of the **Tabs** component.<br>If **SubTabBarStyle** is set, and the **vertical** attribute is **true**, the default value is 56 vp.<br>If **BottomTabBarStyle** is set, and the **vertical** attribute is **true**, the default value is 96 vp.<br>If **BottomTabBarStyle** is set, and the **vertical** attribute is **false**, the default value is the width of the **Tabs** component.<br>**适用版本：** 7 |
| value | [Length](../arkts-apis/arkts-arkui-length-t.md) | 是 | TabBar的宽度值。<br>默认值：<br>未设置[SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md)和[BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md)的TabBar且vertical属性为false时，默认值为Tabs的宽度。<br>未设置SubTabBarStyle和BottomTabBarStyle的TabBar且vertical属性为true时，默认值为56vp。<br>设置SubTabBarStyle样式且vertical属性为false时，默认值为Tabs的宽度。<br>设置SubTabBarStyle样式且vertical属性为true时，默认值为56vp。<br>设置BottomTabBarStyle样式且vertical属性为true时，默认值为96vp。<br>设置BottomTabBarStyle样式且vertical属性为false时，默认值为Tabs的宽度。<br>**适用版本：** 8 |

## cachedMaxCount

```TypeScript
cachedMaxCount(count: number, mode: TabsCacheMode)
```

设置子组件的最大缓存个数及缓存模式。未设置该属性时默认缓存所有子组件且缓存后不会释放。建议根据页签数量和子组件内容复杂度设置count值。

**起始版本：** 19

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本19开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-cachedMaxCount(count: number, mode: TabsCacheMode): TabsAttribute--><!--Device-TabsAttribute-cachedMaxCount(count: number, mode: TabsCacheMode): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| count | number | 是 | 子组件的最大缓存个数。<br>取值范围：[0, +∞)。设置为小于0的值时，子组件不受缓存管理。超出缓存个数时自动释放不再需要的子组件。 |
| mode | [TabsCacheMode](arkts-arkui-tabs-comp-tabscachemode-e.md) | 是 | 子组件的缓存模式。<br>默认值：TabsCacheMode.CACHE_BOTH_SIDE |

## customContentTransition

```TypeScript
customContentTransition(delegate: TabsCustomContentTransitionCallback)
```

自定义Tabs页面切换动画。适用场景：需要个性化页签切换动效时使用，如翻转、淡入淡出、缩放等。

使用说明：

1. 当使用自定义切换动画时，Tabs组件自带的默认切换动画会被禁用，同时，页面也无法跟手滑动。
2. 当设置为undefined时，表示不使用自定义切换动画，仍然使用组件自带的默认切换动画。
3. 当前自定义切换动画不支持打断。
4. 目前自定义切换动画只支持两种场景触发：点击页签和调用TabsController.changeIndex()接口。
5. 当使用自定义切换动画时，Tabs组件支持的事件中，除了onGestureSwipe，其他事件均支持。
6. [onChange](#onchange)和[onAnimationEnd](#onanimationend)事件的触发时机需要特殊说明：如果在第一次自定义动画执行过程中，触发了第二次自定义动画，那么在开始第二次自定义动画时，就会触发第一次自定义动画的onChange和onAnimationEnd事件。
7. 当使用自定义动画时，参与动画的页面布局方式会改为Stack布局。如果开发者未主动设置相关页面的[zIndex](arkts-arkui-common-comp-commonmethod-c.md#zindex)属性，那么所有页面的zIndex值是一样的，页面的渲染层级会按照在组件树上的顺序（即页面的index值顺序）确定。因此，开发者需要主动修改页面的zIndex属性，来控制页面的渲染层级。
8. 此属性不支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

> **说明：** 

> 从API version 20开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-customContentTransition(delegate: TabsCustomContentTransitionCallback): TabsAttribute--><!--Device-TabsAttribute-customContentTransition(delegate: TabsCustomContentTransitionCallback): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| delegate | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Callback invoked when the custom tab transition animation starts.<br>**适用版本：** 11 - 17 |
| delegate | [TabsCustomContentTransitionCallback](arkts-arkui-tabs-comp-tabscustomcontenttransitioncallback-t.md) | 是 | 自定义Tabs页面切换动画开始时触发的回调。<br>**适用版本：** 18 |

## divider

```TypeScript
divider(value: DividerStyle | null)
```

设置区分TabBar和TabContent的分割线样式。如TabBar与TabContent之间需要视觉分隔，可通过divider添加分割线。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-divider(value: DividerStyle | null): TabsAttribute--><!--Device-TabsAttribute-divider(value: DividerStyle | null): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [DividerStyle](arkts-arkui-tabs-comp-dividerstyle-i.md) &#124; null | 是 | 分割线样式，默认不显示分割线。<br>DividerStyle：分割线的样式；<br>null：不显示分割线。 |

## edgeEffect

```TypeScript
edgeEffect(edgeEffect: Optional<EdgeEffect>)
```

设置边缘滑动效果。当滑动到边缘时，根据设置的边缘效果类型执行相应的回弹动作：Spring模式使用弹簧曲线实现弹性回弹效果，Fade模式使用渐变透明度实现视觉反馈，None模式不执行任何边缘效果。边缘效果的触发条件为滑动内容超出容器边界。

> **说明：** 

> 从API version 17开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-edgeEffect(edgeEffect: Optional<EdgeEffect>): TabsAttribute--><!--Device-TabsAttribute-edgeEffect(edgeEffect: Optional<EdgeEffect>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| edgeEffect | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[EdgeEffect](../arkts-apis/arkts-arkui-edgeeffect-e.md)&gt; | 是 | 边缘滑动效果。<br>默认值：EdgeEffect.Spring |

## fadingEdge

```TypeScript
fadingEdge(value: boolean)
```

设置页签超过容器宽度时是否渐隐消失。建议配合[barBackgroundColor](#barbackgroundcolor)属性一起使用，未定义barBackgroundColor属性时，默认显示页签末端为白色的渐隐效果。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-fadingEdge(value: boolean): TabsAttribute--><!--Device-TabsAttribute-fadingEdge(value: boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 页签超过容器宽度时是否渐隐消失。<br>默认值：true，页签超过容器宽度时会渐隐消失。设置为false时，页签超过容器宽度直接截断显示。若未设置[barBackgroundColor](#barbackgroundcolor)属性，页签末端仍会显示默认的白色渐隐效果。 |

## maxSidebarWidth

```TypeScript
maxSidebarWidth(value: Optional<Length>)
```

设置Tabs侧边页签栏在分割线拖拽场景中的最大宽度，不使用该接口设置时不限制最大宽度，此时最大可达到Tabs容器的宽度。分割线拖拽规格详见[sidebarDivider](#sidebardivider)属性说明。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-maxSidebarWidth(value: Optional<Length>): TabsAttribute--><!--Device-TabsAttribute-maxSidebarWidth(value: Optional<Length>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Length](../arkts-apis/arkts-arkui-length-t.md)&gt; | 是 | Tabs侧边页签栏的最大宽度。设置undefined或者异常值时，不限制最大宽度，最大可达到Tabs容器的宽度。 |

## minContentWidth

```TypeScript
minContentWidth(value: Optional<Length>)
```

设置Tabs显示侧边页签栏模式时，在分割线拖拽场景中内容区的最小宽度。不使用该接口设置属性时不限制最小宽度，此时最小宽度默认为0。分割线拖拽规格详见[sidebarDivider](#sidebardivider)属性说明。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-minContentWidth(value: Optional<Length>): TabsAttribute--><!--Device-TabsAttribute-minContentWidth(value: Optional<Length>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Length](../arkts-apis/arkts-arkui-length-t.md)&gt; | 是 | 设置Tabs显示侧边页签栏模式时，内容区的最小宽度。设置undefined或者异常值时，不限制最小宽度，最小宽度为0。 |

## minSidebarWidth

```TypeScript
minSidebarWidth(value: Optional<Length>)
```

设置Tabs侧边页签栏在分割线拖拽场景中的最小宽度。未开启无级拖拽功能且不使用该接口设置时，不限制最小宽度，最小宽度默认为0。从API版本26.1.0开始，设置[sidebarResizable()](#sidebarresizable)属性开启无级拖拽功能时，最小宽度默认为96vp。分割线拖拽规格详见[sidebarDivider()](#sidebardivider)属性说明。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-minSidebarWidth(value: Optional<Length>): TabsAttribute--><!--Device-TabsAttribute-minSidebarWidth(value: Optional<Length>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Length](../arkts-apis/arkts-arkui-length-t.md)&gt; | 是 | Tabs侧边页签栏的最小宽度。未开启无级拖拽功能时，若设置undefined或者异常值，则不限制最小宽度，最小宽度为0。 |

## nestedScroll

```TypeScript
nestedScroll(value: TabsNestedScrollMode | undefined)
```

设置Tabs组件与其父组件的嵌套滚动模式。未设置时默认嵌套滚动模式为[SELF_ONLY](arkts-arkui-tabs-comp-tabsnestedscrollmode-e.md)。

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-nestedScroll(value: TabsNestedScrollMode | undefined): TabsAttribute--><!--Device-TabsAttribute-nestedScroll(value: TabsNestedScrollMode | undefined): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TabsNestedScrollMode](arkts-arkui-tabs-comp-tabsnestedscrollmode-e.md) &#124; undefined | 是 | Tabs组件和父组件的嵌套滚动模式。<br>设置undefined时，Tabs自身滚动，不与父组件联动。 |

## onAnimationEnd

```TypeScript
onAnimationEnd(handler: OnTabsAnimationEndCallback)
```

切换动画结束时触发该回调，包括动画过程中手势中断。当animationDuration为0（关闭动画）时，不触发该回调。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onAnimationEnd(handler: OnTabsAnimationEndCallback): TabsAttribute--><!--Device-TabsAttribute-onAnimationEnd(handler: OnTabsAnimationEndCallback): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Callback triggered upon animation completion or interruption.<br>**适用版本：** 11 - 17 |
| handler | [OnTabsAnimationEndCallback](arkts-arkui-tabs-comp-ontabsanimationendcallback-t.md) | 是 | 切换动画结束时触发的回调。<br>**适用版本：** 18 |

## onAnimationStart

```TypeScript
onAnimationStart(handler: OnTabsAnimationStartCallback)
```

切换动画开始时触发该回调。当[animationDuration](#animationduration)为0时动画关闭且[scrollable](#scrollable)为false时，不触发该回调。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onAnimationStart(handler: OnTabsAnimationStartCallback): TabsAttribute--><!--Device-TabsAttribute-onAnimationStart(handler: OnTabsAnimationStartCallback): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Callback triggered when the transition animation starts.<br>**适用版本：** 11 - 17 |
| handler | [OnTabsAnimationStartCallback](arkts-arkui-tabs-comp-ontabsanimationstartcallback-t.md) | 是 | 切换动画开始时触发的回调。<br>**适用版本：** 18 |

## onBarDisplayModeChange

```TypeScript
onBarDisplayModeChange(callback: Optional<Callback<TabBarDisplayMode>>)
```

页签栏显示模式切换事件。使用callback异步回调。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onBarDisplayModeChange(callback: Optional<Callback<TabBarDisplayMode>>): TabsAttribute--><!--Device-TabsAttribute-onBarDisplayModeChange(callback: Optional<Callback<TabBarDisplayMode>>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Callback](arkts-arkui-common-comp-callback-i.md)&lt;[TabBarDisplayMode](arkts-arkui-tabs-comp-tabbardisplaymode-e.md)&gt;&gt; | 是 | 显示模式变更回调。 |

## onChange

```TypeScript
onChange(event: Callback<number>)
```

Tab页签切换后触发的事件。

满足以下任一条件，即可触发该事件：

1、滑动页面进行页面切换时，组件滑动动画结束后触发。

2、通过[控制器](arkts-arkui-tabs-comp-tabscontroller-c.md)调用[changeIndex](arkts-arkui-tabs-comp-tabscontroller-c.md#changeindex)接口，Tab页签切换后触发。

3、动态修改[状态变量](../../../ui/state-management/arkts-state.md)构造的index属性值，Tab页签切换后触发。

4、点击TabBar页签，Tab页签切换后触发。

> **说明：** 

> 使用自定义页签时，在onChange事件中联动可能会导致滑动页面切换后才执行页签联动，引起自定义页签切换效果延迟。建议在
> [onAnimationStart](#onanimationstart)中监听并刷新当前索引，以确保动效能够及时触发。具体实现可参考
> [示例3](../../../reference/apis-arkui/arkui-ts/ts-container-tabs.md#示例3自定义页签切换联动)。
> 
> 如果在动画过程中index参数发生变化，将使用最新值触发回调。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onChange(event: Callback<number>): TabsAttribute--><!--Device-TabsAttribute-onChange(event: Callback<number>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Index of the active tab. The index starts from 0.<br>**适用版本：** 7 - 17 |
| event | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;number&gt; | 是 | 当前显示页签的索引值，从0开始计算。<br>**适用版本：** 18 |

## onContentDidScroll

```TypeScript
onContentDidScroll(handler: OnTabsContentDidScrollCallback | undefined)
```

监听Tabs页面滑动事件。

在页面滑动过程中，会对视窗内所有页面逐帧触发[OnTabsContentDidScrollCallback](arkts-arkui-tabs-comp-ontabscontentdidscrollcallback-t.md)回调。例如，当视窗内有下标为0、1的两个页面时，会每帧触发两次index值分别为0和1的回调。

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本23开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onContentDidScroll(handler: OnTabsContentDidScrollCallback | undefined): TabsAttribute--><!--Device-TabsAttribute-onContentDidScroll(handler: OnTabsContentDidScrollCallback | undefined): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [OnTabsContentDidScrollCallback](arkts-arkui-tabs-comp-ontabscontentdidscrollcallback-t.md) &#124; undefined | 是 | Tabs滑动时触发的回调，undefined会解绑原有回调。 |

## onContentWillChange

```TypeScript
onContentWillChange(handler: OnTabsContentWillChangeCallback)
```

自定义Tabs页面切换拦截事件能力，新页面即将显示时触发该回调。

满足以下任一条件，即可触发该事件：

1、滑动TabContent切换新页面时触发。

2、通过TabsController.[changeIndex](arkts-arkui-tabs-comp-tabscontroller-c.md#changeindex)接口切换新页面时触发。

3、通过动态修改index属性值切换新页面时触发。

4、通过点击TabBar页签切换新页面时触发。

5、TabBar页签获焦后，通过键盘左右方向键等切换新页面时触发。

> **说明：** 

> 从API version 20开始，该接口支持在[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)中调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onContentWillChange(handler: OnTabsContentWillChangeCallback): TabsAttribute--><!--Device-TabsAttribute-onContentWillChange(handler: OnTabsContentWillChangeCallback): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Callback triggered when a new page is about to be displayed.<br>**适用版本：** 12 - 17 |
| handler | [OnTabsContentWillChangeCallback](arkts-arkui-tabs-comp-ontabscontentwillchangecallback-t.md) | 是 | 自定义Tabs页面切换拦截事件能力，新页面即将显示时触发的回调。<br>**适用版本：** 18 |

## onGestureSwipe

```TypeScript
onGestureSwipe(handler: OnTabsGestureSwipeCallback)
```

在页面跟手滑动过程中，逐帧触发该回调，用于监听当前显示页面的实时滑动状态。

> **说明：** 
> 
> - 当使用customContentTransition自定义切换动画时，此事件不触发。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onGestureSwipe(handler: OnTabsGestureSwipeCallback): TabsAttribute--><!--Device-TabsAttribute-onGestureSwipe(handler: OnTabsGestureSwipeCallback): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Triggered on a frame-by-frame basis during swipe gestures for tab switching.<br>**适用版本：** 11 - 17 |
| handler | [OnTabsGestureSwipeCallback](arkts-arkui-tabs-comp-ontabsgestureswipecallback-t.md) | 是 | 在页面跟手滑动过程中，逐帧触发，用于监听当前显示页面的实时滑动状态。<br>**适用版本：** 18 |

## onSelected

```TypeScript
onSelected(event: Callback<number>)
```

当选中元素改变时触发该回调，返回值为当前选中的元素的索引值。

满足以下任一条件，即可触发该事件：

1. 滑动离手时满足翻页阈值，开始切换动画时触发。

2. 通过[TabsController控制器](arkts-arkui-tabs-comp-tabscontroller-c.md)调用[changeIndex](arkts-arkui-tabs-comp-tabscontroller-c.md#changeindex)接口，开始切换动画时触发。

3. 动态修改[状态变量](../../../ui/state-management/arkts-state.md)构造的index属性值后触发。

4. 通过页签处点击触发。

> **说明：** 

> onSelected回调中不可通过[TabsOptions](arkts-arkui-tabs-comp-tabsoptions-i.md)的index设置当前显示页的索引，不可调用TabsController.changeIndex()方法。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onSelected(event: Callback<number>): TabsAttribute--><!--Device-TabsAttribute-onSelected(event: Callback<number>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;number&gt; | 是 | 当前选中元素的索引。 |

## onShouldBuiltInRecognizerParallelWith

```TypeScript
onShouldBuiltInRecognizerParallelWith(callback: Optional<ShouldBuiltInRecognizerParallelWithCallback>)
```

提供一个回调来设置**Tabs**组件的内置手势与响应链中其他组件的手势。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onShouldBuiltInRecognizerParallelWith(callback: Optional<ShouldBuiltInRecognizerParallelWithCallback>): TabsAttribute--><!--Device-TabsAttribute-onShouldBuiltInRecognizerParallelWith(callback: Optional<ShouldBuiltInRecognizerParallelWithCallback>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ShouldBuiltInRecognizerParallelWithCallback](arkts-arkui-common-comp-shouldbuiltinrecognizerparallelwithcallback-t.md)&gt; | 是 | 使用了一个回调实例当组件进行触摸测试时。 |

## onSidebarStatusChange

```TypeScript
onSidebarStatusChange(callback: Optional<Callback<TabsSidebarStatus>>)
```

侧边页签栏显示状态变化时触发该回调。仅在开启侧边页签栏的无级拖拽功能（即[sidebarResizable](#sidebarresizable)设置为true）时才会触发该回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onSidebarStatusChange(callback: Optional<Callback<TabsSidebarStatus>>): TabsAttribute--><!--Device-TabsAttribute-onSidebarStatusChange(callback: Optional<Callback<TabsSidebarStatus>>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Callback](arkts-arkui-common-comp-callback-i.md)&lt;[TabsSidebarStatus](arkts-arkui-tabs-comp-tabssidebarstatus-e.md)&gt;&gt; | 是 | 当侧边页签栏显示状态变化时，触发该回调。回调返回当前的侧边页签栏显示状态。 |

## onTabBarClick

```TypeScript
onTabBarClick(event: Callback<number>)
```

Tab页签点击后触发的事件。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onTabBarClick(event: Callback<number>): TabsAttribute--><!--Device-TabsAttribute-onTabBarClick(event: Callback<number>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Index of the clicked tab. The index starts from 0.<br>**适用版本：** 10 - 17 |
| event | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;number&gt; | 是 | 被点击页签的索引值，从0开始计算。<br>**适用版本：** 18 |

## onUnselected

```TypeScript
onUnselected(event: Callback<number>)
```

当选中元素改变时触发该回调，返回值为将要隐藏的元素的索引值。

满足以下任一条件，即可触发该事件：

1. 滑动离手时满足翻页阈值，开始切换动画时触发。

2. 通过[TabsController控制器](arkts-arkui-tabs-comp-tabscontroller-c.md)调用[changeIndex](arkts-arkui-tabs-comp-tabscontroller-c.md#changeindex)接口，开始切换动画时触发。

3. 动态修改[状态变量](../../../ui/state-management/arkts-state.md)构造的index属性值后触发。

4. 通过页签处点击触发。

> **说明：** 

> onUnselected回调中不可通过TabsOptions的index设置当前显示页的索引，不可调用TabsController.changeIndex()方法。

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-onUnselected(event: Callback<number>): TabsAttribute--><!--Device-TabsAttribute-onUnselected(event: Callback<number>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](arkts-arkui-common-comp-callback-i.md)&lt;number&gt; | 是 | 将要隐藏元素的索引。 |

## pageFlipMode

```TypeScript
pageFlipMode(mode: Optional<PageFlipMode>)
```

设置鼠标滚轮翻页模式。

**起始版本：** 15

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本15开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-pageFlipMode(mode: Optional<PageFlipMode>): TabsAttribute--><!--Device-TabsAttribute-pageFlipMode(mode: Optional<PageFlipMode>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[PageFlipMode](../arkts-apis/arkts-arkui-pageflipmode-e.md)&gt; | 是 | 鼠标滚轮翻页模式。<br>默认值：PageFlipMode.CONTINUOUS |

## scrollable

```TypeScript
scrollable(value: boolean)
```

设置是否可以通过滑动页面进行页面切换。配合自定义导航按钮或TabBar页签控制切换时，建议设置为false，避免手势滑动与自定义导航逻辑冲突。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-scrollable(value: boolean): TabsAttribute--><!--Device-TabsAttribute-scrollable(value: boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否可以通过滑动页面进行页面切换。<br>默认值：true，可以通过滑动页面进行页面切换。为false时不可滑动切换页面。 |

## showBottomBarOnSidebarCollapse

```TypeScript
showBottomBarOnSidebarCollapse(value: Optional<boolean>)
```

当用户通过侧边页签栏控制按钮收起侧边页签栏时，设置是否同步显示底部页签栏。未通过该接口设置时，不同步显示底部页签栏。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-showBottomBarOnSidebarCollapse(value: Optional<boolean>): TabsAttribute--><!--Device-TabsAttribute-showBottomBarOnSidebarCollapse(value: Optional<boolean>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | 是 | 收起侧边页签栏时是否同步显示底部页签栏。true表示会显示底部页签栏；false表示不会显示底部页签栏。设置undefined时，取默认值false。 |

## showSidebarControlButton

```TypeScript
showSidebarControlButton(value: Optional<boolean>)
```

设置是否显示控制侧边页签栏展开或收起的按钮。点击该按钮可以控制侧边页签栏展开或收起。未通过该接口设置时，默认不显示按钮。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-showSidebarControlButton(value: Optional<boolean>): TabsAttribute--><!--Device-TabsAttribute-showSidebarControlButton(value: Optional<boolean>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | 是 | 侧边页签栏是否显示控制按钮。true表示显示按钮；false表示不显示按钮。设置undefined时，取默认值false。 |

## sidebarBackgroundBlurStyle

```TypeScript
sidebarBackgroundBlurStyle(value: Optional<BlurStyle>)
```

设置Tabs侧边页签栏背景模糊样式。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarBackgroundBlurStyle(value: Optional<BlurStyle>): TabsAttribute--><!--Device-TabsAttribute-sidebarBackgroundBlurStyle(value: Optional<BlurStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[BlurStyle](arkts-arkui-common-comp-blurstyle-e.md)&gt; | 是 | Tabs侧边页签栏背景模糊样式。 |

## sidebarBackgroundColor

```TypeScript
sidebarBackgroundColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏背景颜色。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarBackgroundColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarBackgroundColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏背景颜色。 |

## sidebarBottomBar

```TypeScript
sidebarBottomBar(bottomBar: Optional<ComponentContent>)
```

设置侧边页签栏的固定底部内容，未通过该接口设置时，侧边页签栏不显示自定义固定底部区域。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarBottomBar(bottomBar: Optional<ComponentContent>): TabsAttribute--><!--Device-TabsAttribute-sidebarBottomBar(bottomBar: Optional<ComponentContent>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bottomBar | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ComponentContent](../arkts-apis/arkts-arkui-componentcontent-c.md)&gt; | 是 | 侧边页签栏的固定底部内容。设置undefined时，侧边页签栏不显示自定义固定底部区域。 |

## sidebarDisplayStyle

```TypeScript
sidebarDisplayStyle(style: Optional<TabsSidebarDisplayStyle>)
```

设置Tabs的侧边栏展示模式。未通过该接口设置时，展示模式默认为TabsSidebarDisplayStyle.EMBED。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarDisplayStyle(style: Optional<TabsSidebarDisplayStyle>): TabsAttribute--><!--Device-TabsAttribute-sidebarDisplayStyle(style: Optional<TabsSidebarDisplayStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TabsSidebarDisplayStyle](arkts-arkui-tabs-comp-tabssidebardisplaystyle-e.md)&gt; | 是 | 侧边栏展示模式。设置undefined时，恢复默认展示模式。 |

## sidebarDivider

```TypeScript
sidebarDivider(value: Optional<DividerStyle>)
```

设置Tabs侧边页签栏与内容区之间的分割线样式。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarDivider(value: Optional<DividerStyle>): TabsAttribute--><!--Device-TabsAttribute-sidebarDivider(value: Optional<DividerStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[DividerStyle](arkts-arkui-tabs-comp-dividerstyle-i.md)&gt; | 是 | Tabs侧边页签栏与内容区之间的分割线样式。设置undefined时，不显示分割线。 |

## sidebarFooter

```TypeScript
sidebarFooter(footer: Optional<ComponentContent>)
```

设置侧边页签栏的尾部内容，该区域随页签列表滚动，未通过该接口设置时，侧边页签栏不显示自定义尾部区域。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarFooter(footer: Optional<ComponentContent>): TabsAttribute--><!--Device-TabsAttribute-sidebarFooter(footer: Optional<ComponentContent>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| footer | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ComponentContent](../arkts-apis/arkts-arkui-componentcontent-c.md)&gt; | 是 | 侧边页签栏的尾部内容，该区域随页签列表滚动。设置undefined时，侧边页签栏不显示自定义尾部区域。 |

## sidebarHeader

```TypeScript
sidebarHeader(header: Optional<ComponentContent>)
```

设置侧边页签栏的头部内容，未通过该接口设置时，侧边页签栏不显示自定义头部区域。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarHeader(header: Optional<ComponentContent>): TabsAttribute--><!--Device-TabsAttribute-sidebarHeader(header: Optional<ComponentContent>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| header | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ComponentContent](../arkts-apis/arkts-arkui-componentcontent-c.md)&gt; | 是 | 侧边页签栏的头部内容。<br>设置undefined时，侧边页签栏不显示自定义头部区域。 |

## sidebarPosition

```TypeScript
sidebarPosition(position: Optional<BarPosition>)
```

设置侧边栏标签栏的位置。侧边栏标签栏的位置不受**垂直***属性的影响。它始终位于Tabs容器的开始或结束一侧，无论**垂直**设置如何。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarPosition(position: Optional<BarPosition>): TabsAttribute--><!--Device-TabsAttribute-sidebarPosition(position: Optional<BarPosition>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| position | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[BarPosition](arkts-arkui-tabs-comp-barposition-e.md)&gt; | 是 | 侧边页签栏的显示位置。<br>设置undefined时，恢复默认显示位置。 |

## sidebarResizable

```TypeScript
sidebarResizable(value: Optional<boolean>)
```

设置是否开启侧边页签栏的无级拖拽功能。开启后，侧边页签栏支持通过无级拖拽调整宽度，并在折叠、展开状态之间切换；若同时设置了显示侧边页签栏的展开或收起按钮，还可切换至隐藏状态。未通过该接口设置时，不开启无级拖拽功能。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarResizable(value: Optional<boolean>): TabsAttribute--><!--Device-TabsAttribute-sidebarResizable(value: Optional<boolean>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | 是 | 是否开启侧边页签栏的无级拖拽功能。true表示开启无级拖拽功能；false表示关闭无级拖拽功能。设置undefined时，取默认值false。 |

## sidebarSearchable

```TypeScript
sidebarSearchable(searchOptions?: TabsSidebarSearchableOptions)
```

设置侧边页签栏的搜索选项。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarSearchable(searchOptions?: TabsSidebarSearchableOptions): TabsAttribute--><!--Device-TabsAttribute-sidebarSearchable(searchOptions?: TabsSidebarSearchableOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| searchOptions | [TabsSidebarSearchableOptions](arkts-arkui-tabs-comp-tabssidebarsearchableoptions-i.md) | 否 | 侧边页签栏的搜索选项。不设置时不显示搜索框。 |

## sidebarSelectedBoardColor

```TypeScript
sidebarSelectedBoardColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏中页签的背板颜色。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarSelectedBoardColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarSelectedBoardColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏中页签的背板颜色。<br>设置undefined时，恢复系统默认颜色。<br>默认值：**#19007DFF**。 |

## sidebarSelectedIconColor

```TypeScript
sidebarSelectedIconColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏中页签图标的选中态颜色。

> **说明：** 
> 
> - 该属性只适用于Symbol、SVG类型图片。
> - 当页签样式为BottomTabBarStyle时，其iconStyle属性中TabBarIconStyle的selectedColor优先级高于sidebarSelectedIconColor。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarSelectedIconColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarSelectedIconColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏中页签图标的选中态颜色，只适用于Symbol、SVG类型图片。<br>设置undefined时，恢复系统默认颜色。<br>默认值：**#ff182431**。 |

## sidebarSelectedTextColor

```TypeScript
sidebarSelectedTextColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏中页签文本的选中态颜色。

> **说明：** 
> 
> - 当页签样式为SubTabBarStyle或BottomTabBarStyle时（二者作为tabBar参数互斥使用），其labelStyle属性中LabelStyle的selectedColor优先级高于sidebarSelectedTextColor。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarSelectedTextColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarSelectedTextColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏中页签文本的选中态颜色。<br>设置undefined时，恢复系统默认颜色。<br>默认值：**#ff182431**。 |

## sidebarTitleBar

```TypeScript
sidebarTitleBar(value: Optional<TabsSidebarTitleBarOptions>)
```

设置侧边页签栏的标题栏，标题栏显示在[sidebarHeader](#sidebarheader)设置的头部区域上方。设置标题栏后，[showSidebarControlButton](#showsidebarcontrolbutton)控制的展开或收起按钮会从其显示时的默认左侧位置移动到标题栏的右侧。未通过该接口设置时，侧边页签栏不显示标题栏。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarTitleBar(value: Optional<TabsSidebarTitleBarOptions>): TabsAttribute--><!--Device-TabsAttribute-sidebarTitleBar(value: Optional<TabsSidebarTitleBarOptions>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TabsSidebarTitleBarOptions](arkts-arkui-tabs-comp-tabssidebartitlebaroptions-i.md)&gt; | 是 | 侧边页签栏的标题栏配置。设置undefined时，侧边页签栏不显示标题栏。 |

## sidebarUnselectedIconColor

```TypeScript
sidebarUnselectedIconColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏中页签图标的非选中态颜色。

> **说明：** 
> 
> - 该属性只适用于Symbol、SVG类型图片。
> - 当页签样式为BottomTabBarStyle时，其iconStyle属性中TabBarIconStyle的unselectedColor优先级高于sidebarUnselectedIconColor。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarUnselectedIconColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarUnselectedIconColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏中页签图标的非选中态颜色，只适用于Symbol、SVG类型图片。<br>设置undefined时，恢复系统默认颜色。<br>默认值：**#99182431**。 |

## sidebarUnselectedTextColor

```TypeScript
sidebarUnselectedTextColor(value: Optional<ResourceColor>)
```

设置Tabs侧边页签栏中页签文本的非选中态颜色。

> **说明：** 
> 
> - 当页签样式为SubTabBarStyle或BottomTabBarStyle时（二者作为tabBar参数互斥使用），其labelStyle属性中LabelStyle的unselectedColor优先级高于sidebarUnselectedTextColor。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarUnselectedTextColor(value: Optional<ResourceColor>): TabsAttribute--><!--Device-TabsAttribute-sidebarUnselectedTextColor(value: Optional<ResourceColor>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)&gt; | 是 | Tabs侧边页签栏中页签文本的非选中态颜色。<br>设置undefined时，恢复系统默认颜色。<br>默认值：**#99182431**。 |

## sidebarWidth

```TypeScript
sidebarWidth(value: Optional<Length>)
```

设置Tabs侧边页签栏的宽度。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-sidebarWidth(value: Optional<Length>): TabsAttribute--><!--Device-TabsAttribute-sidebarWidth(value: Optional<Length>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[Length](../arkts-apis/arkts-arkui-length-t.md)&gt; | 是 | Tabs侧边页签栏的宽度。 |

## tabViewCustomization

```TypeScript
tabViewCustomization(value: Optional<TabViewCustomization>)
```

设置Tabs侧边页签栏自定义配置，主要用于控制页签可见性、分组、排序。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-tabViewCustomization(value: Optional<TabViewCustomization>): TabsAttribute--><!--Device-TabsAttribute-tabViewCustomization(value: Optional<TabViewCustomization>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TabViewCustomization](arkts-arkui-tabs-comp-tabviewcustomization-i.md)&gt; | 是 | 侧边页签栏自定义配置项，设置为undefined时清空自定义配置。 |

## topBarFloatingStyle

```TypeScript
topBarFloatingStyle(style: Optional<TopFloatingTabBarStyle>)
```

设置TabBar的顶部悬浮样式。仅当[barStyle](#barstyle)设置为TabBarStyle.TOP时生效。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-topBarFloatingStyle(style: Optional<TopFloatingTabBarStyle>): TabsAttribute--><!--Device-TabsAttribute-topBarFloatingStyle(style: Optional<TopFloatingTabBarStyle>): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[TopFloatingTabBarStyle](arkts-arkui-tabs-comp-topfloatingtabbarstyle-i.md)&gt; | 是 | TabBar的顶部悬浮样式配置。设置undefined时，取消顶部悬浮样式，恢复默认样式。 |

## vertical

```TypeScript
vertical(value: boolean)
```

设置是否为纵向Tabs。横向Tabs（默认）适用于底部导航栏、顶部页签切换等场景；纵向Tabs适用于侧边栏导航、设置页面分类等场景。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsAttribute-vertical(value: boolean): TabsAttribute--><!--Device-TabsAttribute-vertical(value: boolean): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否为纵向Tabs。<br>默认值：false，横向Tabs，为true时纵向Tabs。<br>当横向Tabs设置height为auto时，Tabs组件高度自适应子组件高度，即为[tabBar](arkts-arkui-tabcontent-comp-attribute.md#tabbar)高度+ divider线宽+TabContent高度+Tabs组件的上下padding值+Tabs组件的上下border宽度。<br>当纵向Tabs设置width为auto时，Tabs组件宽度自适应子组件宽度，即为tabBar宽度+divider线宽+ TabContent宽度+左右padding值+左右border宽度。<br>尽量保持每一个页面中的子组件尺寸大小一致，避免滑动页面时出现页面切换动画跳动现象。 |
