# TabsSidebarSearchFilterCallback

```TypeScript
declare type TabsSidebarSearchFilterCallback = (tabIndex: number, text: string) => boolean
```

Search filter callback.

**Since:** 26.0.1

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.1.

<!--Device-unnamed-declare type TabsSidebarSearchFilterCallback = (tabIndex: number, text: string) => boolean--><!--Device-unnamed-declare type TabsSidebarSearchFilterCallback = (tabIndex: number, text: string) => boolean-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| tabIndex | number | Yes | Index of the tab to filter, ranging from 0 to the total number of tabs minus 1. This count includes tabs hidden by the search filter or **tabBarVisibility**. |
| text | string | Yes | The current search text. |

**Return value:**

| Type | Description |
| --- | --- |
| boolean | Returns **true** if the tab matches the search criteria, **false** otherwise. |
