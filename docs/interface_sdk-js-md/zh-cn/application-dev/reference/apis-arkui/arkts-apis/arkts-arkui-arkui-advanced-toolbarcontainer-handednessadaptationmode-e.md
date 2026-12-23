# HandednessAdaptationMode

```TypeScript
export enum HandednessAdaptationMode
```

跟手模式枚举。适配仅在容器宽度大于600vp、容器内只有一个工具栏且工具栏不处于FIXED状态时生效，与ToolBarFloatingConfigs中的draggable是否开启无关。垂直停靠在左右侧时，工具栏根据操作手调整到对应侧；水平停靠时，工具栏调整到操作手对应边的相邻角。

**起始版本：** 26.1.0

<!--Device-unnamed-export enum HandednessAdaptationMode--><!--Device-unnamed-export enum HandednessAdaptationMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## DEFAULT

```TypeScript
DEFAULT = 1
```

启用跟手。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-HandednessAdaptationMode-DEFAULT = 1--><!--Device-HandednessAdaptationMode-DEFAULT = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## NONE

```TypeScript
NONE = 0
```

不启用跟手。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-HandednessAdaptationMode-NONE = 0--><!--Device-HandednessAdaptationMode-NONE = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
