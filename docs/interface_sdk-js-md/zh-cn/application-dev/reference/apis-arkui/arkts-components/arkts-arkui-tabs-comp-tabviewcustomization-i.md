# TabViewCustomization

```TypeScript
interface TabViewCustomization
```

Tabs侧边页签栏的自定义配置。

**起始版本：** 26.1.0

<!--Device-unnamed-interface TabViewCustomization--><!--Device-unnamed-interface TabViewCustomization-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## orderMap

```TypeScript
orderMap?: Map<number, number>
```

页签的排序配置，仅作用于侧边页签栏。

**类型：** Map&lt;number, number&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabViewCustomization-orderMap?: Map<number, number>--><!--Device-TabViewCustomization-orderMap?: Map<number, number>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## sectionMap

```TypeScript
sectionMap?: Map<number, SidebarSection>
```

页签的分组配置，仅作用于侧边页签栏。

**类型：** Map&lt;number, [SidebarSection](arkts-arkui-tabcontent-comp-sidebarsection-i.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabViewCustomization-sectionMap?: Map<number, SidebarSection>--><!--Device-TabViewCustomization-sectionMap?: Map<number, SidebarSection>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## visibilityMap

```TypeScript
visibilityMap?: Map<number, TabVisibility>
```

页签可见性配置，仅作用于侧边页签栏。

**类型：** Map&lt;number, [TabVisibility](arkts-arkui-tabcontent-comp-tabvisibility-e.md)&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabViewCustomization-visibilityMap?: Map<number, TabVisibility>--><!--Device-TabViewCustomization-visibilityMap?: Map<number, TabVisibility>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
