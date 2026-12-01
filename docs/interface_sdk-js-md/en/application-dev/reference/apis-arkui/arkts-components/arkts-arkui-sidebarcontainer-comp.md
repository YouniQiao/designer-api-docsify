# SideBarContainer

Provides a container that allows the sidebar to be shown and hidden. The sidebar and content area are defined by child components, with the first child component representing the sidebar and the second representing the content area. It supports sidebar navigation layout scenarios, where the sidebar can be shown or hidden through a control button or gesture, improving app navigation efficiency.

> **NOTE:** 
> 
> The APIs of this module are supported since API version 8. Updates will be marked with a superscript to indicate
> their

## Child Components

Supported

> **NOTE:** 
> 
> - Allowed child component types: built-in and custom components, excluding rendering control types ([if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md),[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), and [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md)).
> 
> - This component must contain two child components.
> 
> - If there are three or more child components, only the first and second child components are displayed. If there is only one child component, the sidebar is displayed, and the content area is blank.
> 
> - The focus navigation is performed in the content area and then in the sidebar of the **SideBarContainer** component.

## SideBarContainer

```TypeScript
SideBarContainer(type?: SideBarContainerType)
```

Creates a sidebar container.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-SideBarContainerInterface-(type?: SideBarContainerType): SideBarContainerAttribute--><!--Device-SideBarContainerInterface-(type?: SideBarContainerType): SideBarContainerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | [SideBarContainerType](arkts-arkui-sidebarcontainer-comp-sidebarcontainertype-e.md) | No | Display type of the sidebar. <br>Default value: **SideBarContainerType.Embed** |

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [ButtonIconOptions](arkts-arkui-sidebarcontainer-comp-buttoniconoptions-i.md) | Describes the icons of the sidebar control button. |
| [ButtonStyle](arkts-arkui-sidebarcontainer-comp-buttonstyle-i.md) | Describes the style of the sidebar control button. |
| [DividerStyle](arkts-arkui-sidebarcontainer-comp-dividerstyle-i.md) | Sets the divider style. |

### Enums

| Name | Description |
| --- | --- |
| [SideBarContainerType](arkts-arkui-sidebarcontainer-comp-sidebarcontainertype-e.md) | Enumerates the sidebar types of the container. |
| [SideBarPosition](arkts-arkui-sidebarcontainer-comp-sidebarposition-e.md) | Enumerates the positions of the sidebar. |
