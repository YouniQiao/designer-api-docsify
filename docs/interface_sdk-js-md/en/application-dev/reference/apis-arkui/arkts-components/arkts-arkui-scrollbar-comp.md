# ScrollBar

The **ScrollBar** component is used together with scrollable components, such as [ArcList](arkts-arkui-arclist-comp.md), [List](arkts-arkui-list-comp.md), [Grid](arkts-arkui-grid-comp.md), Scroll, and [WaterFlow](arkts-arkui-waterflow-comp.md), to provide visual scrolling indication and control capabilities, and supports custom scrollbar styles.

> **NOTE:** 
> 
> - This component is supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.
> 
> - If the size of the main axis direction is not set for **ScrollBar**, the **maxSize** value in the [layout constraints](../arkts-apis/arkts-arkui-framenode-layoutconstraint-i.md) of the parent component is used. If the parent component of the **ScrollBar** component contains a scrollable component, such as [ArcList](arkts-arkui-arclist-comp.md), [List](arkts-arkui-list-comp.md), [Grid](arkts-arkui-grid-comp.md), Scroll, or [WaterFlow](arkts-arkui-waterflow-comp.md), you are advised to set the size in the main axis direction of the **ScrollBar**;otherwise, the size in the main axis direction of **ScrollBar** may become infinite.

## Child Components

This component can contain a single child component.

## ScrollBar

```TypeScript
ScrollBar(value: ScrollBarOptions)
```

Creates a scroll bar.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-ScrollBarInterface-(value: ScrollBarOptions): ScrollBarAttribute--><!--Device-ScrollBarInterface-(value: ScrollBarOptions): ScrollBarAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [ScrollBarOptions](arkts-arkui-scrollbar-comp-scrollbaroptions-i.md) | Yes | Parameters of the **ScrollBar** component. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ScrollBarAttribute](arkts-arkui-scrollbar-comp-attribute.md#scrollbarattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ScrollBarOptions](arkts-arkui-scrollbar-comp-scrollbaroptions-i.md) | Parameters of the **ScrollBar** component. |

### Enums

| Name | Description |
| --- | --- |
| [ScrollBarDirection](arkts-arkui-scrollbar-comp-scrollbardirection-e.md) | Enumerates the scrolling directions. |
