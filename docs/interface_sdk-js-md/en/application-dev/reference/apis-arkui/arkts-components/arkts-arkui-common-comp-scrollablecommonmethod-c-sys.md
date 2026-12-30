# ScrollableCommonMethod (System API)

```TypeScript
declare class ScrollableCommonMethod<T> extends CommonMethod<T>
```

CommonScrollableMethod

**Inheritance/Implementation:** ScrollableCommonMethod extends CommonMethod&lt;T&gt;

**Since:** 11

<!--Device-unnamed-declare class ScrollableCommonMethod<T> extends CommonMethod<T>--><!--Device-unnamed-declare class ScrollableCommonMethod<T> extends CommonMethod<T>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## focusScrollAlign

```TypeScript
focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T
```

Sets the focus scroll alignment and focus scroll mode. Supported only by List and by Scroll that scrolls horizontally or vertically. Grid, WaterFlow, and Scroll that scrolls in a free direction do not support this attribute. Setting or resetting this attribute does not request focus or scroll immediately. The next focus move uses the current configuration. If this attribute is not set, the component keeps its original focus reveal rules. The focus scroll mode determines when to align to the specified position. The focus scroll alignment determines where the focus reveal target is displayed after alignment. This attribute does not change the focus order. The component that needs to be displayed by scrolling when a focus move triggers scrolling is called the focus reveal target. By default, the focus reveal target is the focused component. If the focus frame is drawn by an ancestor of the focused component, that ancestor is the focus reveal target. ScrollAlign.START: Start alignment. Aligns the focus reveal target with the start of the effective visible area. The start of the effective visible area is the larger of the 5 vp reserved for the focus frame and contentStartOffset. The two values are not added together. If the ListItemGroup enables a sticky header, the header is avoided and the start of the focus reveal target is aligned with the end of the header. ScrollAlign.END: End alignment. Aligns the focus reveal target with the end of the effective visible area. The end of the effective visible area is the larger of the 5 vp reserved for the focus frame and contentEndOffset. The two values are not added together. If the ListItemGroup enables a sticky footer, the footer is avoided and the end of the focus reveal target is aligned with the start of the footer. ScrollAlign.CENTER: Center alignment. Aligns the center of the focus reveal target with the center of the entire content area. ScrollAlign.AUTO: Automatic alignment. Displays the focus reveal target as completely as possible within the scrollable range. If the visible ranges are the same, the shorter scrolling distance is preferred. For a list item in a ListItemGroup, the sticky header and sticky footer also need to be avoided. The when-needed mode and the always mode have the same effect. The alignment position is limited by the scrollable range. For example, if List has scrolled to the start and the first list item still cannot be centered, List does not add blank space at the start of the list to center it. When List enables sticky, the areas occupied by the header and footer of a ListItemGroup are calculated as a whole row. If the focus reveal target is the ListItemGroup itself, the header, the footer, or a component in these two areas, the header or footer of that ListItemGroup does not need to be avoided. When center alignment and the when-needed mode are selected, if the focus reveal target is not completely within the effective visible area, for example, it is partially covered by a sticky header or sticky footer, or it does not fully fall within the area after the reserved space at both ends, scrolling is required. When scrolling is required, the center of the focus reveal target is aligned with the center of the entire content area. The space occupied by the header and footer is not subtracted when the center is calculated. If the focus reveal target is completely within the effective visible area, the position is kept.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ScrollableCommonMethod-focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T--><!--Device-ScrollableCommonMethod-focusScrollAlign(align: ScrollAlign | undefined, options?: FocusScrollOptions): T-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| align | [ScrollAlign](arkts-arkui-scroll-comp-scrollalign-e.md) &#124; undefined | Yes | Focus scroll alignment, which specifies the position of the focus reveal target in the content area after scrolling. Passing undefined or an invalid value resets this attribute. The effect is the same as when this attribute is not set. |
| options | [FocusScrollOptions](../arkts-apis/arkts-arkui-focusscrolloptions-i-sys.md) | No | Focus scroll options. The mode parameter of FocusScrollOptions sets the focus scroll mode, which determines when to align to the specified position. If this parameter is not set, the when-needed mode is used. |

**Return value:**

| Type | Description |
| --- | --- |
| T | Returns the current scrollable component. |
