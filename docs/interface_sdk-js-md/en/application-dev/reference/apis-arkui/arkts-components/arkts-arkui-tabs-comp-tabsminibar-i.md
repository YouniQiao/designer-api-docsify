# TabsMiniBar

```TypeScript
declare interface TabsMiniBar
```

Sets the attributes of the MiniBar.

**Since:** 26.1.0

<!--Device-unnamed-declare interface TabsMiniBar--><!--Device-unnamed-declare interface TabsMiniBar-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## barLayoutMode

```TypeScript
barLayoutMode?: TabsMiniBarLayoutMode
```

Sets the bar layout mode for MiniBar and TabBar. Default value: TabsMiniBarLayoutMode.HORIZONTAL.

**Type:** [TabsMiniBarLayoutMode](arkts-arkui-tabs-comp-tabsminibarlayoutmode-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-barLayoutMode?: TabsMiniBarLayoutMode--><!--Device-TabsMiniBar-barLayoutMode?: TabsMiniBarLayoutMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## builder

```TypeScript
builder?: ComponentContent
```

Sets the builder for the MiniBar.

**Type:** [ComponentContent](../arkts-apis/arkts-arkui-componentcontent-c.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-builder?: ComponentContent--><!--Device-TabsMiniBar-builder?: ComponentContent-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## miniBarStyle

```TypeScript
miniBarStyle?: TabsMiniBarStyle
```

Style of the MiniBar. Default value: TabsMiniBarStyle.COLLAPSE.

**Type:** [TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-miniBarStyle?: TabsMiniBarStyle--><!--Device-TabsMiniBar-miniBarStyle?: TabsMiniBarStyle-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## miniBarWidth

```TypeScript
miniBarWidth?: TabsMiniBarWidth
```

Sets the width of the MiniBar.

**Type:** [TabsMiniBarWidth](arkts-arkui-tabs-comp-tabsminibarwidth-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-miniBarWidth?: TabsMiniBarWidth--><!--Device-TabsMiniBar-miniBarWidth?: TabsMiniBarWidth-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onBarStyleChange

```TypeScript
onBarStyleChange?: BarStyleChangeCallback
```

Callback function for the bar style changes.

**Type:** [BarStyleChangeCallback](arkts-arkui-tabs-comp-barstylechangecallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-onBarStyleChange?: BarStyleChangeCallback--><!--Device-TabsMiniBar-onBarStyleChange?: BarStyleChangeCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onMiniBarAnimationEnd

```TypeScript
onMiniBarAnimationEnd?: Callback<TabsMiniBarStyle>
```

Callback for ending the folding and unfolding animation of the MiniBar.

**Type:** [Callback](arkts-arkui-common-comp-callback-i.md)&lt;[TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-onMiniBarAnimationEnd?: Callback<TabsMiniBarStyle>--><!--Device-TabsMiniBar-onMiniBarAnimationEnd?: Callback<TabsMiniBarStyle>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onMiniBarAnimationStart

```TypeScript
onMiniBarAnimationStart?: MiniBarAnimationStartCallback
```

Start callback of the folding and unfolding animation of the MiniBar.

**Type:** [MiniBarAnimationStartCallback](arkts-arkui-tabs-comp-minibaranimationstartcallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-onMiniBarAnimationStart?: MiniBarAnimationStartCallback--><!--Device-TabsMiniBar-onMiniBarAnimationStart?: MiniBarAnimationStartCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onTabBarAnimationStart

```TypeScript
onTabBarAnimationStart?: TabBarAnimationStartCallback
```

Start callback of the folding and unfolding animation of the TabBar.

**Type:** [TabBarAnimationStartCallback](arkts-arkui-tabs-comp-tabbaranimationstartcallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBar-onTabBarAnimationStart?: TabBarAnimationStartCallback--><!--Device-TabsMiniBar-onTabBarAnimationStart?: TabBarAnimationStartCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
