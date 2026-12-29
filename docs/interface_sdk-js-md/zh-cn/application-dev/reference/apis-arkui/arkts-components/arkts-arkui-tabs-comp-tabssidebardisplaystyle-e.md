# TabsSidebarDisplayStyle

```TypeScript
declare enum TabsSidebarDisplayStyle
```

侧边栏展示模式枚举。

**起始版本：** 26.0.1

<!--Device-unnamed-declare enum TabsSidebarDisplayStyle--><!--Device-unnamed-declare enum TabsSidebarDisplayStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## DISPLACE

```TypeScript
DISPLACE = 1
```

推挤模式。内容区宽度保持不变，显示侧边栏时将内容区部分区域挤出容器外。适用于需要保持内容区宽度不变的场景。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsSidebarDisplayStyle-DISPLACE = 1--><!--Device-TabsSidebarDisplayStyle-DISPLACE = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## EMBED

```TypeScript
EMBED = 0
```

嵌入模式。侧边栏嵌入到容器内，与内容区并列显示。显示侧边栏时内容区宽度相应减少，侧边栏与内容区共同占满容器宽度。适用于需要同时展示侧边栏和内容区的场景。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-TabsSidebarDisplayStyle-EMBED = 0--><!--Device-TabsSidebarDisplayStyle-EMBED = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
