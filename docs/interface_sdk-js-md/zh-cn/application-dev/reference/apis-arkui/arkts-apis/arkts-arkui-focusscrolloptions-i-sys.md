# FocusScrollOptions（系统接口）

```TypeScript
declare interface FocusScrollOptions
```

[focusScrollAlign](../arkts-components/arkts-arkui-common-comp-scrollablecommonmethod-c-sys.md#focusscrollalign)属性的参数对象，用于设置走焦滚动模式。

**起始版本：** 26.1.0

<!--Device-unnamed-declare interface FocusScrollOptions--><!--Device-unnamed-declare interface FocusScrollOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

## mode

```TypeScript
mode?: FocusScrollMode
```

走焦滚动模式。未设置、传入undefined或无效值时，使用默认值FocusScrollMode.WHEN_NEEDED。

**类型：** [FocusScrollMode](arkts-arkui-focusscrollmode-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-FocusScrollOptions-mode?: FocusScrollMode--><!--Device-FocusScrollOptions-mode?: FocusScrollMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
