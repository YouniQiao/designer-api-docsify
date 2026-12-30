# FloatingTabBarWidth

```TypeScript
interface FloatingTabBarWidth
```

提供了一个接口，用于设置不同断点处的tab宽度的浮动栏宽度。

> **说明：** 

> - barWidth生效优先级高于该接口，barWidth和该接口都没有生效时，TabBar宽度使用默认计算规则。

> - TabBar宽度默认计算规则如下：子节点数量等于4个时，TabBar最大宽度为328vp；子节点数量大于等于5个时，TabBar最大宽度为360vp；Tabs宽度大于等于1140vp时，TabBar的宽高会放大到1.15倍。

**起始版本：** 26.0.0

<!--Device-unnamed-interface FloatingTabBarWidth--><!--Device-unnamed-interface FloatingTabBarWidth-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## largeBarWidth

```TypeScript
largeBarWidth?: Length
```

大型设备的条形宽度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarWidth-largeBarWidth?: Length--><!--Device-FloatingTabBarWidth-largeBarWidth?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## mediumBarWidth

```TypeScript
mediumBarWidth?: Length
```

介质设备的条形宽度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarWidth-mediumBarWidth?: Length--><!--Device-FloatingTabBarWidth-mediumBarWidth?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## smallBarWidth

```TypeScript
smallBarWidth?: Length
```

小设备的条形宽度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarWidth-smallBarWidth?: Length--><!--Device-FloatingTabBarWidth-smallBarWidth?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
