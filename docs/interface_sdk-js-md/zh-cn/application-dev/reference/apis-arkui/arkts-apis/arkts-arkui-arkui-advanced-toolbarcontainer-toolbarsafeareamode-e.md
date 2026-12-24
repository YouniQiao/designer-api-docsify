# ToolBarSafeAreaMode

```TypeScript
export enum ToolBarSafeAreaMode
```

业务内容避让策略枚举。效果请参考示例2。

**起始版本：** 26.1.0

<!--Device-unnamed-export enum ToolBarSafeAreaMode--><!--Device-unnamed-export enum ToolBarSafeAreaMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## NONE

```TypeScript
NONE = 0
```

不进行避让，工具栏覆盖在业务内容上方。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarSafeAreaMode-NONE = 0--><!--Device-ToolBarSafeAreaMode-NONE = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## PADDING

```TypeScript
PADDING = 1
```

通过内边距使业务内容和背景均避开工具栏区域。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarSafeAreaMode-PADDING = 1--><!--Device-ToolBarSafeAreaMode-PADDING = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## SAFEAREA_PADDING

```TypeScript
SAFEAREA_PADDING = 2
```

通过安全区内边距使可交互内容避开工具栏区域，业务内容背景可通过对背景节点设置宽高LayoutPolicy.matchParent及ignoreLayoutSafeArea()延伸至工具栏下方。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarSafeAreaMode-SAFEAREA_PADDING = 2--><!--Device-ToolBarSafeAreaMode-SAFEAREA_PADDING = 2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
