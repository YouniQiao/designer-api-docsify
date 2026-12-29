# FloatingTabBarStyle

```TypeScript
interface FloatingTabBarStyle
```

提供浮动条模式选项的接口。

**起始版本：** 26.0.0

<!--Device-unnamed-interface FloatingTabBarStyle--><!--Device-unnamed-interface FloatingTabBarStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## adaptiveTabItemLayout

```TypeScript
adaptiveTabItemLayout?: boolean
```

页签图标与文本的布局是否随断点变化自适应切换。设置为true时，会跟随断点变化在上下布局和水平布局间切换。设置为false时，不跟随切换。

默认值：false。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-adaptiveTabItemLayout?: boolean--><!--Device-FloatingTabBarStyle-adaptiveTabItemLayout?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## adaptToHandedness

```TypeScript
adaptToHandedness?: boolean
```

是否适应手感。

**类型：** boolean

**默认值：** false

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-adaptToHandedness?: boolean--><!--Device-FloatingTabBarStyle-adaptToHandedness?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## barBottomMargin

```TypeScript
barBottomMargin?: Length
```

栏与选项卡底部之间的距离。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-barBottomMargin?: Length--><!--Device-FloatingTabBarStyle-barBottomMargin?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## barSideMargin

```TypeScript
barSideMargin?: Length
```

条形的左右边距的宽度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-barSideMargin?: Length--><!--Device-FloatingTabBarStyle-barSideMargin?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## barWidth

```TypeScript
barWidth?: FloatingTabBarWidth
```

不同断点处的tab宽度的条形宽度。

**类型：** [FloatingTabBarWidth](arkts-arkui-tabs-comp-floatingtabbarwidth-i.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-barWidth?: FloatingTabBarWidth--><!--Device-FloatingTabBarStyle-barWidth?: FloatingTabBarWidth-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## maskColor

```TypeScript
maskColor?: ResourceColor
```

蒙版的颜色。

**类型：** [ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-maskColor?: ResourceColor--><!--Device-FloatingTabBarStyle-maskColor?: ResourceColor-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## maskHeight

```TypeScript
maskHeight?: Length
```

遮罩的高度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-maskHeight?: Length--><!--Device-FloatingTabBarStyle-maskHeight?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## maxWidth

```TypeScript
maxWidth?: Length
```

页签栏的最大宽度。不能以百分比形式设置。

**类型：** [Length](../arkts-apis/arkts-arkui-length-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-maxWidth?: Length--><!--Device-FloatingTabBarStyle-maxWidth?: Length-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## offset

```TypeScript
offset?: Position | Edges | LocalizedEdges
```

条形的偏移量。

**类型：** Position &#124; Edges &#124; [LocalizedEdges](../arkts-apis/arkts-arkui-localizededges-i.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-offset?: Position | Edges | LocalizedEdges--><!--Device-FloatingTabBarStyle-offset?: Position | Edges | LocalizedEdges-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## systemMaterial

```TypeScript
systemMaterial?: UIMaterial.ImmersiveMaterial
```

材质的样式。

**类型：** [UIMaterial.ImmersiveMaterial](../arkts-apis/arkts-arkui-uimaterial-immersivematerial-c.md)

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

<!--Device-FloatingTabBarStyle-systemMaterial?: UIMaterial.ImmersiveMaterial--><!--Device-FloatingTabBarStyle-systemMaterial?: UIMaterial.ImmersiveMaterial-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
