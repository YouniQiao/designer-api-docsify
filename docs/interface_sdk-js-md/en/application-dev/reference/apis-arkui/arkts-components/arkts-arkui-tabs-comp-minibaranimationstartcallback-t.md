# MiniBarAnimationStartCallback

```TypeScript
declare type MiniBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, miniBarWidth: number) => void
```

Callback triggered when the folding and unfolding animation of the MiniBar starts to be executed.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-unnamed-declare type MiniBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, miniBarWidth: number) => void--><!--Device-unnamed-declare type MiniBarAnimationStartCallback = (barStyle: TabsMiniBarStyle, miniBarWidth: number) => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| barStyle | [TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md) | Yes | Animation target style of the MiniBar. |
| miniBarWidth | number | Yes | Animation target width of the MiniBar. |
