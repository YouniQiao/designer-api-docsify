# FocusScrollMode (System API)

```TypeScript
declare enum FocusScrollMode
```

Defines whether to align to the specified position when focus moves. In the when-needed mode, the scrollable component checks whether the focus reveal target is within the effective visible area. For example, when a button is close to the list edge, the button itself can be fully displayed, but the focus frame may not be fully displayed. Therefore, the scrollable component determines the effective visible area as follows: 
- Reserve 5 vp at the start and end of the content area to fully display the focus frame. If contentStartOffset or 
contentEndOffset is set, each end uses the larger of the offset that takes effect at that end and 5 vp. The two values are not added together. 
- For a list item in a ListItemGroup, also exclude the area currently covered by a sticky header or sticky footer.

**Since:** 26.1.0

<!--Device-unnamed-declare enum FocusScrollMode--><!--Device-unnamed-declare enum FocusScrollMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

## ALWAYS

```TypeScript
ALWAYS = 1
```

Always mode. On each focus move, the target is aligned according to the specified focus scroll alignment even if the focus reveal target is completely visible. If the target is already at the specified alignment position, no scrolling is performed.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-FocusScrollMode-ALWAYS = 1--><!--Device-FocusScrollMode-ALWAYS = 1-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.

## WHEN_NEEDED

```TypeScript
WHEN_NEEDED = 0
```

When-needed mode. If the focus reveal target is completely within the effective visible area, no scrolling is performed. If the length of the focus reveal target along the scrolling direction is greater than the effective visible area and the target already covers the entire area, no scrolling is performed either. In other cases, the target is aligned according to the specified focus scroll alignment.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-FocusScrollMode-WHEN_NEEDED = 0--><!--Device-FocusScrollMode-WHEN_NEEDED = 0-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
