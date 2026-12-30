# FocusScrollMode（系统接口）

```TypeScript
declare enum FocusScrollMode
```

定义走焦时是否按指定位置对齐。按需模式时，滚动组件会判断走焦露出对象是否位于有效可见区域内。例如，按钮紧贴列表边缘时，按钮本身虽然能完整显示，但焦点框可能显示不全。为此，滚动组件按以下方式确定有效可见区域。在内容区的起始端和末端分别预留5vp，用于完整显示焦点框。如果设置了contentStartOffset或contentEndOffset，每一端取该端生效的偏移量和5vp中的较大值，两者不叠加。对于ListItemGroup内的列表项，还需排除当前被吸顶header或吸底footer遮挡的区域。

**起始版本：** 26.1.0

<!--Device-unnamed-declare enum FocusScrollMode--><!--Device-unnamed-declare enum FocusScrollMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

## ALWAYS

```TypeScript
ALWAYS = 1
```

始终模式。每次走焦时，即使走焦露出对象完全可见，也按指定的走焦对齐方式对齐。已处于指定的对齐位置时不滚动。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-FocusScrollMode-ALWAYS = 1--><!--Device-FocusScrollMode-ALWAYS = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

## WHEN_NEEDED

```TypeScript
WHEN_NEEDED = 0
```

按需模式。走焦露出对象完全位于有效可见区域内时，不滚动。如果走焦露出对象沿滚动方向的长度大于有效可见区域，且已覆盖整个区域，也不滚动。其他情况下，按指定的走焦对齐方式对齐。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-FocusScrollMode-WHEN_NEEDED = 0--><!--Device-FocusScrollMode-WHEN_NEEDED = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。
