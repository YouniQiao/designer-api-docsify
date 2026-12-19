# BarStyleChangeCallback

```TypeScript
declare type BarStyleChangeCallback = (miniBarStyle: TabsMiniBarStyle,
    tabBarStyle: TabsMiniBarStyle, miniBarWidth: number, tabBarWidth: number,
    mode: TabsMiniBarChangeMode) => void
```

Declares the function for style change callback.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-unnamed-declare type BarStyleChangeCallback = (miniBarStyle: TabsMiniBarStyle,    tabBarStyle: TabsMiniBarStyle, miniBarWidth: number, tabBarWidth: number,    mode: TabsMiniBarChangeMode) => void--><!--Device-unnamed-declare type BarStyleChangeCallback = (miniBarStyle: TabsMiniBarStyle,    tabBarStyle: TabsMiniBarStyle, miniBarWidth: number, tabBarWidth: number,    mode: TabsMiniBarChangeMode) => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| miniBarStyle | [TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md) | Yes | Current MiniBar style. |
| tabBarStyle | [TabsMiniBarStyle](arkts-arkui-tabs-comp-tabsminibarstyle-e.md) | Yes | Current TabBar style. |
| miniBarWidth | number | Yes | Current MiniBar width. |
| tabBarWidth | number | Yes | Current TabBar width. |
| mode | [TabsMiniBarChangeMode](arkts-arkui-tabs-comp-tabsminibarchangemode-e.md) | Yes | Bar change mode. |
