# SidebarSection

```TypeScript
declare interface SidebarSection
```

侧边页签栏分组对象，用于将页签按标题归类展示。

**起始版本：** 26.1.0

<!--Device-unnamed-declare interface SidebarSection--><!--Device-unnamed-declare interface SidebarSection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## order

```TypeScript
order?: number
```

分组的排序序号，序号越小排序越靠前。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SidebarSection-order?: number--><!--Device-SidebarSection-order?: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## title

```TypeScript
title: ResourceStr
```

分组标题，文本显示在被分组页签的上方，设置相同标题的页签会归类到同一组。设置空字符串时，该页签不属于任何分组。

**类型：** [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SidebarSection-title: ResourceStr--><!--Device-SidebarSection-title: ResourceStr-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## titleStyle

```TypeScript
titleStyle?: SidebarSectionTitleStyle
```

分组标题的字体样式。默认值：SidebarSectionTitleStyle.STANDARD

**类型：** [SidebarSectionTitleStyle](arkts-arkui-tabcontent-comp-sidebarsectiontitlestyle-e.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SidebarSection-titleStyle?: SidebarSectionTitleStyle--><!--Device-SidebarSection-titleStyle?: SidebarSectionTitleStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
