# BarOverlapMode

```TypeScript
declare enum BarOverlapMode
```

TabBar与TabContent的重叠模式枚举。

**起始版本：** 26.1.0

<!--Device-unnamed-declare enum BarOverlapMode--><!--Device-unnamed-declare enum BarOverlapMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SAFE_AREA_PADDING

```TypeScript
SAFE_AREA_PADDING = 2
```

TabBar区域成为TabContent的安全区内边距（[safeAreaPadding](arkts-arkui-common-comp-commonmethod-c.md#safeareapadding)），TabContent可延伸到TabBar区域，同时TabBar背后变模糊。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-BarOverlapMode-SAFE_AREA_PADDING = 2--><!--Device-BarOverlapMode-SAFE_AREA_PADDING = 2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## STACK

```TypeScript
STACK = 1
```

TabBar叠加在TabContent之上，TabContent占满全部空间。等价于barOverlap(true)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-BarOverlapMode-STACK = 1--><!--Device-BarOverlapMode-STACK = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## STANDARD

```TypeScript
STANDARD = 0
```

TabBar不与TabContent重叠，TabContent高度等于Tabs高度减去TabBar高度。等价于[barOverlap](arkts-arkui-tabs-comp-attribute.md#baroverlap)(false)。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-BarOverlapMode-STANDARD = 0--><!--Device-BarOverlapMode-STANDARD = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
