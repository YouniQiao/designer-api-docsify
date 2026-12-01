# ArcScrollBar

The **ArcScrollBar** component is an arc-shaped scroll bar suitable for scenarios that require an arc-shaped scroll bar, such as circular screens. It is designed to be used together with scrollable components such as [ArcList](arkts-arkui-arclist-comp.md), [List](arkts-arkui-list-comp.md), [Grid](arkts-arkui-grid-comp.md), Scroll, and [WaterFlow](arkts-arkui-waterflow-comp.md).

> **NOTE:** 

> - This component is supported since API version 18. Updates will be marked with a superscript to indicate their earliest API version.
> 
> - When the width and height of the **ArcScrollBar** component are not set, the **maxSize** value specified in its parent component LayoutConstraint is used as the width and height. If the parent component of the **ArcScrollBar** component contains scrollable components, such as [ArcList](arkts-arkui-arclist-comp.md), [List](arkts-arkui-list-comp.md),[Grid](arkts-arkui-grid-comp.md), Scroll, or [WaterFlow](arkts-arkui-waterflow-comp.md), you are advised to set the width and height of the
> **ArcScrollBar** component. Otherwise, the width and height of the component may be infinite.
> 
> - This component can be used on phones, PCs/2-in-1 devices, tablets, TVs, and wearables. In API version 22 and earlier, using this component on phones, PCs/2-in-1 devices, tablets, and TVs will generate a compilation warning,but the component can still run normally.

## Child Components

Not supported

## ArcScrollBar

```TypeScript
ArcScrollBar(options: ArcScrollBarOptions)
```

A constructor used to create an **ArcScrollBar** instance.

**Since:** 18

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-ArcScrollBarInterface-(options: ArcScrollBarOptions): ArcScrollBarAttribute--><!--Device-ArcScrollBarInterface-(options: ArcScrollBarOptions): ArcScrollBarAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Circle

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [ArcScrollBarOptions](arkts-arkui-arcscrollbar-comp-arcscrollbaroptions-i.md) | Yes | Parameters of the **ArcScrollBar** component. |

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [ArcScrollBarOptions](arkts-arkui-arcscrollbar-comp-arcscrollbaroptions-i.md) | Represents the parameters used to construct an **ArcScrollBar** component. |
