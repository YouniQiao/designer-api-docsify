# @ohos.arkui.advanced.MultiNavigation

## Modules to Import

```TypeScript
import { SplitPolicy, MultiNavigation, MultiNavPathStack } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [MultiNavPathStack](arkts-arkui-arkui-advanced-multinavigation-multinavpathstack-c.md) | The route stack of **MultiNavigation** can only be created by the user and cannot be obtained through callbacks. Do not use events or APIs such as [onReady](../arkts-components/arkts-arkui-navdestination-comp-attribute.md#onready) of [NavDestination](../arkts-components/arkts-arkui-navdestination-comp.md) to obtain **NavPathStack** and perform stack operations, as this may cause unpredictable issues. |

### Structs

| Name | Description |
| --- | --- |
| [MultiNavigation](arkts-arkui-arkui-advanced-multinavigation-multinavigation-s.md) | The **MultiNavigation** component is a component that supports multi-column navigation, providing multi-layer page stack management capabilities. It uses **MultiNavPathStack** to uniformly manage the navigation stacks of different page types such as the home page, detail page, and full-screen page. It supports intelligent routing strategies such as left-to-right stack clearing, making it suitable for complex navigation scenarios on large-screen devices such as tablets and foldables, optimizing the page transition experience and improving user operation efficiency. |

### Types

| Name | Description |
| --- | --- |
| [NavDestinationBuildFunction](arkts-arkui-navdestinationbuildfunction-t.md) | Represents the function used by the **MultiNavigation** component to load navigation destination pages. |
| [OnHomeShowOnTopCallback](arkts-arkui-onhomeshowontopcallback-t.md) | Represents the callback invoked when the home page is displayed at the top of the stack. |
| [OnNavigationModeChangeCallback](arkts-arkui-onnavigationmodechangecallback-t.md) | Represents the callback invoked when the mode of the **MultiNavigation** component changes. |

### Enums

| Name | Description |
| --- | --- |
| [SplitPolicy](arkts-arkui-arkui-advanced-multinavigation-splitpolicy-e.md) | Enumerates the types of pages in **MultiNavigation**. |
