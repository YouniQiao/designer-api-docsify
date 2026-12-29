# TabBarBadgeStyle

```TypeScript
declare interface TabBarBadgeStyle
```

页签信息标记样式对象。

**起始版本：** 26.1.0

<!--Device-unnamed-declare interface TabBarBadgeStyle--><!--Device-unnamed-declare interface TabBarBadgeStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## maxCount

```TypeScript
maxCount?: number
```

信息标记内容显示的最大数量。该属性只在value为number类型时生效，未设置时不限制最大数量，按实际value显示。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabBarBadgeStyle-maxCount?: number--><!--Device-TabBarBadgeStyle-maxCount?: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## value

```TypeScript
value?: TabBarBadgeType
```

信息标记内容。未设置或设置为undefined时，信息标记显示为无内容的圆点。

**类型：** [TabBarBadgeType](arkts-arkui-tabcontent-comp-tabbarbadgetype-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabBarBadgeStyle-value?: TabBarBadgeType--><!--Device-TabBarBadgeStyle-value?: TabBarBadgeType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
