# TabsSidebarStatus

```TypeScript
declare enum TabsSidebarStatus
```

侧边页签栏显示状态枚举。该枚举用于[onSidebarStatusChange](arkts-arkui-tabs-comp-attribute.md#onsidebarstatuschange)回调，通知开发者侧边页签栏在隐藏、折叠、展开状态之间切换。仅在页签栏以侧边栏样式显示时有效。

**起始版本：** 26.1.0

<!--Device-unnamed-declare enum TabsSidebarStatus--><!--Device-unnamed-declare enum TabsSidebarStatus-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## COLLAPSED

```TypeScript
COLLAPSED = 1
```

折叠状态。侧边页签栏以固定96vp宽度显示。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsSidebarStatus-COLLAPSED = 1--><!--Device-TabsSidebarStatus-COLLAPSED = 1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## EXPANDED

```TypeScript
EXPANDED = 2
```

展开状态。侧边页签栏以大于96vp的宽度显示。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsSidebarStatus-EXPANDED = 2--><!--Device-TabsSidebarStatus-EXPANDED = 2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## HIDDEN

```TypeScript
HIDDEN = 0
```

隐藏状态。侧边页签栏完全隐藏，不可见。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-TabsSidebarStatus-HIDDEN = 0--><!--Device-TabsSidebarStatus-HIDDEN = 0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
