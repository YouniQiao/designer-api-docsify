# FocusScrollOptions (System API)

```TypeScript
declare interface FocusScrollOptions
```

Parameter object of the [focusScrollAlign](../arkts-components/arkts-arkui-common-comp-scrollablecommonmethod-c-sys.md#focusscrollalign) attribute, used to set the focus scroll mode.

**Since:** 26.1.0

<!--Device-unnamed-declare interface FocusScrollOptions--><!--Device-unnamed-declare interface FocusScrollOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

## mode

```TypeScript
mode?: FocusScrollMode
```

Focus scroll mode. If this parameter is not set, or undefined or an invalid value is passed, the default value FocusScrollMode.WHEN_NEEDED is used.

**Type:** [FocusScrollMode](arkts-arkui-focusscrollmode-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-FocusScrollOptions-mode?: FocusScrollMode--><!--Device-FocusScrollOptions-mode?: FocusScrollMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
