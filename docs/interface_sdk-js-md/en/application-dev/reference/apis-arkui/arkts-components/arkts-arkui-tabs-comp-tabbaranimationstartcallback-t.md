# TabBarAnimationStartCallback

```TypeScript
declare type TabBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, tabBarWidth: number) => void
```

Callback triggered when the folding and unfolding animation of the TabBar starts to execute.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-unnamed-declare type TabBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, tabBarWidth: number) => void--><!--Device-unnamed-declare type TabBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, tabBarWidth: number) => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| barStyle | [TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md) | Yes | Animation target style of the TabBar. |
| tabBarWidth | number | Yes | Animation target width of the TabBar. |
