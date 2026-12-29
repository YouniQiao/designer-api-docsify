# TabsSidebarDisplayStyle

```TypeScript
declare enum TabsSidebarDisplayStyle
```

Enumerates the sidebar display modes.

**Since:** 26.0.1

<!--Device-unnamed-declare enum TabsSidebarDisplayStyle--><!--Device-unnamed-declare enum TabsSidebarDisplayStyle-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## DISPLACE

```TypeScript
DISPLACE = 1
```

Displace mode. The width of the content area remains unchanged. When the sidebar is displayed, part of the content area is pushed out of the container. This mode applies to scenarios where the width of the content area needs to remain unchanged.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarDisplayStyle-DISPLACE = 1--><!--Device-TabsSidebarDisplayStyle-DISPLACE = 1-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## EMBED

```TypeScript
EMBED = 0
```

Embedded mode. The sidebar is embedded in the container and displayed side by side with the content area. When the sidebar is displayed, the width of the content area is reduced accordingly, and the sidebar and the content area together occupy the full width of the container. This mode applies to scenarios where the sidebar and the content area need to be displayed simultaneously.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-TabsSidebarDisplayStyle-EMBED = 0--><!--Device-TabsSidebarDisplayStyle-EMBED = 0-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
