# TabsMiniBarWidth

```TypeScript
declare interface TabsMiniBarWidth
```

Defines the width of the MiniBar under different Tabs container widths.

**Since:** 26.1.0

<!--Device-unnamed-declare interface TabsMiniBarWidth--><!--Device-unnamed-declare interface TabsMiniBarWidth-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## largeBarWidth

```TypeScript
largeBarWidth?: Length
```

Sets the width of the MiniBar when the Tabs container width is greater than 840vp, or when the width is between 600vp and 840vp and the aspect ratio is greater than 0.8. It cannot be set in percentage.

**Type:** [Length](../arkts-apis/arkts-arkui-length-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBarWidth-largeBarWidth?: Length--><!--Device-TabsMiniBarWidth-largeBarWidth?: Length-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## mediumBarWidth

```TypeScript
mediumBarWidth?: Length
```

Sets the width of the MiniBar when the Tabs container width is between 440vp and 600vp, or when the width is between 600vp and 840vp and the aspect ratio is less than 0.8. It cannot be set in percentage.

**Type:** [Length](../arkts-apis/arkts-arkui-length-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBarWidth-mediumBarWidth?: Length--><!--Device-TabsMiniBarWidth-mediumBarWidth?: Length-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## smallBarWidth

```TypeScript
smallBarWidth?: Length
```

Sets the width of the MiniBar when the Tabs container width is less than 440vp. It cannot be set in percentage.

**Type:** [Length](../arkts-apis/arkts-arkui-length-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsMiniBarWidth-smallBarWidth?: Length--><!--Device-TabsMiniBarWidth-smallBarWidth?: Length-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
