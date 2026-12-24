# SegmentButtonV2InteractionMode

```TypeScript
export declare enum SegmentButtonV2InteractionMode
```

拖拽交互模式枚举，用于设置单选分段按钮的拖拽方式。

**起始版本：** 26.1.0

<!--Device-unnamed-export declare enum SegmentButtonV2InteractionMode--><!--Device-unnamed-export declare enum SegmentButtonV2InteractionMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## FOLLOWING_DRAG

```TypeScript
FOLLOWING_DRAG = 0
```

跟手拖拽。从当前选中项开始拖拽时，选中项背景连续跟随手指移动，选中项下标在拖拽过程中保持不变，在手指抬起时通过$selectedIndex通知更新。未配置backgroundSystemMaterial时，开启该模式不会增加材质形变或光源效果。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SegmentButtonV2InteractionMode-FOLLOWING_DRAG = 0--><!--Device-SegmentButtonV2InteractionMode-FOLLOWING_DRAG = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## NORMAL_DRAG

```TypeScript
NORMAL_DRAG = 1
```

普通拖拽。从当前选中项开始拖拽时，选中项背景按选项位置过渡，在手指拖拽跨项时通过$selectedIndex通知更新选中项下标。配置backgroundSystemMaterial时，保留原材质反馈（包括配置的光源效果）。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SegmentButtonV2InteractionMode-NORMAL_DRAG = 1--><!--Device-SegmentButtonV2InteractionMode-NORMAL_DRAG = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
