# scroll_common

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [ScrollSnapOffsetProvider](arkts-arkui-scrollsnapoffsetprovider-i.md) | Used to customize the distance and suction position of the kickout roll. This API applies to the scrollSnapStrategy attribute of the Grid, WaterFlow, and List components, After implementing the API, you can transfer the object to scrollSnapStrategy. For a complete example, refer to [Example 24 (Custom Scroll Adsorption Position)](../../../reference/apis-arkui/arkui-ts/ts-container-grid.md# Example 24 Custom Scroll Adsorption Position). |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [FocusScrollOptions](arkts-arkui-focusscrolloptions-i-sys.md) | Parameter object of the [focusScrollAlign](../arkts-components/arkts-arkui-common-comp-scrollablecommonmethod-c-sys.md#focusscrollalign) attribute, used to set the focus scroll mode. |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [FocusScrollMode](arkts-arkui-focusscrollmode-e-sys.md) | Defines whether to align to the specified position when focus moves. In the when-needed mode, the scrollable component checks whether the focus reveal target is within the effective visible area. For example, when a button is close to the list edge, the button itself can be fully displayed, but the focus frame may not be fully displayed. Therefore, the scrollable component determines the effective visible area as follows:  - Reserve 5 vp at the start and end of the content area to fully display the focus frame. If contentStartOffset or  contentEndOffset is set, each end uses the larger of the offset that takes effect at that end and 5 vp. The two values are not added together.  - For a list item in a ListItemGroup, also exclude the area currently covered by a sticky header or sticky footer. |
<!--DelEnd-->
