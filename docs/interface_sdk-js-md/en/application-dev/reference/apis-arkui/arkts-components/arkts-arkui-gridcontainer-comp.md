# GridContainer

A vertical grid layout container, used only in grid layout scenarios. The grid layout implements responsive layout by dividing the container width into a specified number of columns, allowing child components to occupy different numbers of columns and offsets. It is suitable for responsive page layouts, multi-column content display, dashboard layouts, and other scenarios.

## Child Components

Supported

## GridContainer

```TypeScript
GridContainer(value?: GridContainerOptions)
```

Creates a vertical grid layout container.

**Since:** 7

**Deprecated since:** 9

**Substitutes:** grid_col/GridColInterface and grid_row/GridRowInterface

<!--Device-GridContainerInterface-(value?: GridContainerOptions): GridContainerAttribute--><!--Device-GridContainerInterface-(value?: GridContainerOptions): GridContainerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [GridContainerOptions](arkts-arkui-gridcontainer-comp-gridcontaineroptions-i.md) | No | Configuration parameter of **GridContainer**, used to set the number of columns, device width type, gutter, and margin of the grid layout. If not passed, the default configuration is used. |

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [GridContainerOptions](arkts-arkui-gridcontainer-comp-gridcontaineroptions-i.md) | Defines the grid layout container configuration parameter object, used to set the number of columns, device width type, gutter, and margin for the **GridContainer** component. |

### Enums

| Name | Description |
| --- | --- |
| [SizeType](arkts-arkui-gridcontainer-comp-sizetype-e.md) | Enumerates device width types, used to distinguish device types of different widths in the grid layout to implement responsive layout. |
