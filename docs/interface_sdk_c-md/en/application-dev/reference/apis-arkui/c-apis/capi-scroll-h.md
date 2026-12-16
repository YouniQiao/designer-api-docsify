# scroll.h

## Overview

Defines the enumerations related to the **Scroll** component, such as the scrolling direction, edge effect, scrollbar state, content clipping, nested scrolling, scrolling state, and scrolling source, which are used to configure and listen for the behavior of the **Scroll** component and related scrollable components.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_EdgeEffect](#arkui_edgeeffect) | ArkUI_EdgeEffect | Enumerates the effects used at the edges of the component when the boundary of the scrollable content is reached. The default value is **ARKUI_EDGE_EFFECT_NONE** for the **Grid**, **Scroll**, and **WaterFlow** components, and **ARKUI_EDGE_EFFECT_SPRING** for the **List** component. |
| [ArkUI_BarState](#arkui_barstate) | ArkUI_BarState | Enumerates the scrollbar states of the **TextArea** and **TextEditor** components. |
| [ArkUI_EffectEdge](#arkui_effectedge) | ArkUI_EffectEdge | Enumerates the edges for which the effect takes effect when the boundary of the scrollable content is reached. |
| [ArkUI_ScrollDirection](#arkui_scrolldirection) | ArkUI_ScrollDirection | Enumerates the scrolling directions of the Scroll component. |
| [ArkUI_ScrollSnapAlign](#arkui_scrollsnapalign) | ArkUI_ScrollSnapAlign | Enumerates the alignment modes of list items when scrolling ends. |
| [ArkUI_ScrollSnapAnimationSpeed](#arkui_scrollsnapanimationspeed) | ArkUI_ScrollSnapAnimationSpeed | Enumerates scroll snap animation speeds for list components. |
| [ArkUI_ScrollBarDisplayMode](#arkui_scrollbardisplaymode) | ArkUI_ScrollBarDisplayMode | Enumerates the scrollbar display modes. |
| [ArkUI_ContentClipMode](#arkui_contentclipmode) | ArkUI_ContentClipMode | Enumerates the content clipping modes of scrollable components. |
| [ArkUI_ScrollNestedMode](#arkui_scrollnestedmode) | ArkUI_ScrollNestedMode | Enumerates nested scrolling modes. |
| [ArkUI_ScrollEdge](#arkui_scrolledge) | ArkUI_ScrollEdge | Enumerates the edges to which the component scrolls. |
| [ArkUI_ScrollAlignment](#arkui_scrollalignment) | ArkUI_ScrollAlignment | Enumerates how the list item to scroll to is aligned with the container. |
| [ArkUI_ScrollState](#arkui_scrollstate) | ArkUI_ScrollState | Enumerates the scrolling states. |
| [ArkUI_ScrollSource](#arkui_scrollsource) | ArkUI_ScrollSource | Enumerates scroll sources. |
| [OH_ArkUI_FastScrollMode](#oh_arkui_fastscrollmode) | OH_ArkUI_FastScrollMode | The optional optimization mode is invoked each time the enumeration scrolls to the specified index.<br> This mode only works in scrolling of the driving picture. When this mode is omitted, OH_ARKUI_FAST_SCROLL_MODE_NONE is used to retain the original behavior of the component. via [NODE_LIST_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), [NODE_GRID_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), or [NODE_WATER_FLOW_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) .value[4].i32 Sets the desired mode. This parameter is valid only when.value[1].i32 is set to 1. WaterFlow also requires the [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode) layout mode. This optimization is supported by List, Grid, and WaterFlow with sliding window layout mode. Retained sub-items include sub-assemblies in the viewport at the beginning and end of the animation, sub-assemblies needed to determine the actual layout of the target, and cross-row and cross-column items that intersect the target viewport.<br> > **Note: * *<br>> > - When the scrolling distance is large and the jump is triggered, the system usually scrolls continuously from > the starting position for about 2 screens, then jumps to a position about 2 screens from the final stop position, > and continues to scroll to the final position. A screen refers to the length of the visible area of the scrolling > component in the scrolling direction. > - Skip creation or measurement only for the above skipped scroll path; Subcomponents that need to be displayed in > two consecutive scrolls are still created and measured as needed. The actual creation and measurement range is > also affected by factors such as alignment, extra offset, and subassembly size, and is not fixed to 4 screens. > - Fast scrolling does not guarantee that every subcomponent on the scroll path is traversed and displayed. > - When a value that is not defined in this enumeration is transferred to.value[4].i32, the > OH_ARKUI_FAST_SCROLL_MODE_NONE is used. Fast scrolling optimization is not enabled. Other scrolling parameters > still take effect according to the original rules.<br> For Grid, cross-row and cross-column information for target and intermediate items may not be determined at the beginning of the scrolling. OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE can create intermediate GridItems on demand to obtain this information; OH_AKUI_FAST_SCroll_MODE_SKIP_CREATE_AND_MEASURE requires complete and accurate span information to be provided in advance via [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode), as detailed below. This requirement does not apply to OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE and OH_ARKUI_FAST_SCROLL_MODE_NONE.<br> When using OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE, if there are children that have not been created and have an unknown span, you need to pass the [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md) Configure the complete row/column span to ensure that the information can be obtained before the corresponding subitem is created. Configure the irregular subitem index through [OH_ArkUI_GridLayoutOptions_SetIrregularIndexes()](capi-grid-h.md#oh_arkui_gridlayoutoptions_setirregularindexes), Provide their spans via [OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetirregularsizebyindexcallback) and comply with the requirements of these interfaces; Custom positioning is subject to the location and span requirements of [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback). Apply the configuration through [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback), and then set [NODE_GRID_LAYOUT_OPTIONS](capi-arkui-nodeattributetype.md#arkui_nodeattributetype). Span information should cover all row and column items that occupy rows and columns that affect the target position, including intermediate items outside the target viewport; Do not only provide the span of the target item, and each span must be consistent with the actual content. This requirement is specific to the occupied row and column, and does not require that the measured pixel size be known in advance.<br> This mode only supports inputs that meet the above span prerequisites. When a span is missing or inconsistent with the actual content, scrolling results are not guaranteed and are not automatically demoted to another mode. Rollover requests do not synchronously return arrival results or span missing errors. OH_ARKUI_FAST_SCroll_MODE_NONE and OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE do not add the above span requirements.<br> * |

## Enum type description

### ArkUI_EdgeEffect

```c
enum ArkUI_EdgeEffect
```

**Description**

Enumerates the effects used at the edges of the component when the boundary of the scrollable content is reached. The default value is **ARKUI_EDGE_EFFECT_NONE** for the **Grid**, **Scroll**, and **WaterFlow** components, and **ARKUI_EDGE_EFFECT_SPRING** for the **List** component.

<!--Device-enum ArkUI_EdgeEffect--><!--Device-enum ArkUI_EdgeEffect-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_EDGE_EFFECT_SPRING = 0 | Spring effect. When at one of the edges, the component can move beyond the bounds based on the initial speed or through touches, and produces a bounce effect when the user releases their finger.<br><!--Device-ARKUI_EDGE_EFFECT_SPRING = 0--><!--Device-ARKUI_EDGE_EFFECT_SPRING = 0-End--> |
| ARKUI_EDGE_EFFECT_FADE | Fade effect. When at one of the edges, the component produces a fade effect.<br><!--Device-ARKUI_EDGE_EFFECT_FADE--><!--Device-ARKUI_EDGE_EFFECT_FADE-End--> |
| ARKUI_EDGE_EFFECT_NONE | No effect when the component is at one of the edges.<br><!--Device-ARKUI_EDGE_EFFECT_NONE--><!--Device-ARKUI_EDGE_EFFECT_NONE-End--> |

### ArkUI_BarState

```c
enum ArkUI_BarState
```

**Description**

Enumerates the scrollbar states of the **TextArea** and **TextEditor** components.

<!--Device-enum ArkUI_BarState--><!--Device-enum ArkUI_BarState-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

| Enum item | Description |
| -- | -- |
| ARKUI_BAR_STATE_OFF = 0 | Not displayed.<br><!--Device-ARKUI_BAR_STATE_OFF = 0--><!--Device-ARKUI_BAR_STATE_OFF = 0-End--> |
| ARKUI_BAR_STATE_AUTO = 1 | Displayed on demand (The scrollbar is displayed when being touched and disappears 2 seconds later.)<br><!--Device-ARKUI_BAR_STATE_AUTO = 1--><!--Device-ARKUI_BAR_STATE_AUTO = 1-End--> |
| ARKUI_BAR_STATE_ON = 2 | Always displayed.<br><!--Device-ARKUI_BAR_STATE_ON = 2--><!--Device-ARKUI_BAR_STATE_ON = 2-End--> |

### ArkUI_EffectEdge

```c
enum ArkUI_EffectEdge
```

**Description**

Enumerates the edges for which the effect takes effect when the boundary of the scrollable content is reached.

<!--Device-enum ArkUI_EffectEdge--><!--Device-enum ArkUI_EffectEdge-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 18

| Enum item | Description |
| -- | -- |
| ARKUI_EFFECT_EDGE_START = 1 | Start edge.<br><!--Device-ARKUI_EFFECT_EDGE_START = 1--><!--Device-ARKUI_EFFECT_EDGE_START = 1-End--> |
| ARKUI_EFFECT_EDGE_END = 2 | End edge.<br><!--Device-ARKUI_EFFECT_EDGE_END = 2--><!--Device-ARKUI_EFFECT_EDGE_END = 2-End--> |

### ArkUI_ScrollDirection

```c
enum ArkUI_ScrollDirection
```

**Description**

Enumerates the scrolling directions of the Scroll component.

<!--Device-enum ArkUI_ScrollDirection--><!--Device-enum ArkUI_ScrollDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_DIRECTION_VERTICAL = 0 | Vertical scrolling only.<br><!--Device-ARKUI_SCROLL_DIRECTION_VERTICAL = 0--><!--Device-ARKUI_SCROLL_DIRECTION_VERTICAL = 0-End--> |
| ARKUI_SCROLL_DIRECTION_HORIZONTAL | Horizontal scrolling only.<br><!--Device-ARKUI_SCROLL_DIRECTION_HORIZONTAL--><!--Device-ARKUI_SCROLL_DIRECTION_HORIZONTAL-End--> |
| ARKUI_SCROLL_DIRECTION_NONE = 3 | Scrolling disabled.<br><!--Device-ARKUI_SCROLL_DIRECTION_NONE = 3--><!--Device-ARKUI_SCROLL_DIRECTION_NONE = 3-End--> |
| ARKUI_SCROLL_DIRECTION_FREE = 4 | Free scrolling. This value supports both vertical and horizontal scrolling, and is available only in the **Scroll** component.<br>**Since**: 20<br><!--Device-ARKUI_SCROLL_DIRECTION_FREE = 4--><!--Device-ARKUI_SCROLL_DIRECTION_FREE = 4-End--> |

### ArkUI_ScrollSnapAlign

```c
enum ArkUI_ScrollSnapAlign
```

**Description**

Enumerates the alignment modes of list items when scrolling ends.

<!--Device-enum ArkUI_ScrollSnapAlign--><!--Device-enum ArkUI_ScrollSnapAlign-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_SNAP_ALIGN_NONE = 0 | No alignment mode.<br><!--Device-ARKUI_SCROLL_SNAP_ALIGN_NONE = 0--><!--Device-ARKUI_SCROLL_SNAP_ALIGN_NONE = 0-End--> |
| ARKUI_SCROLL_SNAP_ALIGN_START | The first item in the view is aligned at the start of the list.<br><!--Device-ARKUI_SCROLL_SNAP_ALIGN_START--><!--Device-ARKUI_SCROLL_SNAP_ALIGN_START-End--> |
| ARKUI_SCROLL_SNAP_ALIGN_CENTER | The middle items in the view are aligned in the center of the list.<br><!--Device-ARKUI_SCROLL_SNAP_ALIGN_CENTER--><!--Device-ARKUI_SCROLL_SNAP_ALIGN_CENTER-End--> |
| ARKUI_SCROLL_SNAP_ALIGN_END | The last item in the view is aligned at the end of the list.<br><!--Device-ARKUI_SCROLL_SNAP_ALIGN_END--><!--Device-ARKUI_SCROLL_SNAP_ALIGN_END-End--> |

### ArkUI_ScrollSnapAnimationSpeed

```c
enum ArkUI_ScrollSnapAnimationSpeed
```

**Description**

Enumerates scroll snap animation speeds for list components.

<!--Device-enum ArkUI_ScrollSnapAnimationSpeed--><!--Device-enum ArkUI_ScrollSnapAnimationSpeed-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_SNAP_ANIMATION_NORMAL = 0 | Normal scroll snap animation speed.<br><!--Device-ARKUI_SCROLL_SNAP_ANIMATION_NORMAL = 0--><!--Device-ARKUI_SCROLL_SNAP_ANIMATION_NORMAL = 0-End--> |
| ARKUI_SCROLL_SNAP_ANIMATION_SLOW = 1 | Slow scroll snap animation speed.<br><!--Device-ARKUI_SCROLL_SNAP_ANIMATION_SLOW = 1--><!--Device-ARKUI_SCROLL_SNAP_ANIMATION_SLOW = 1-End--> |

### ArkUI_ScrollBarDisplayMode

```c
enum ArkUI_ScrollBarDisplayMode
```

**Description**

Enumerates the scrollbar display modes.

<!--Device-enum ArkUI_ScrollBarDisplayMode--><!--Device-enum ArkUI_ScrollBarDisplayMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_BAR_DISPLAY_MODE_OFF = 0 | Not displayed.<br><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_OFF = 0--><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_OFF = 0-End--> |
| ARKUI_SCROLL_BAR_DISPLAY_MODE_AUTO | Displayed when the screen is touched and hidden after 2s.<br><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_AUTO--><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_AUTO-End--> |
| ARKUI_SCROLL_BAR_DISPLAY_MODE_ON | Always displayed.<br><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_ON--><!--Device-ARKUI_SCROLL_BAR_DISPLAY_MODE_ON-End--> |

### ArkUI_ContentClipMode

```c
enum ArkUI_ContentClipMode
```

**Description**

Enumerates the content clipping modes of scrollable components.

<!--Device-enum ArkUI_ContentClipMode--><!--Device-enum ArkUI_ContentClipMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 18

| Enum item | Description |
| -- | -- |
| ARKUI_CONTENT_CLIP_MODE_CONTENT_ONLY = 0 | Clip to the content area only.<br><!--Device-ARKUI_CONTENT_CLIP_MODE_CONTENT_ONLY = 0--><!--Device-ARKUI_CONTENT_CLIP_MODE_CONTENT_ONLY = 0-End--> |
| ARKUI_CONTENT_CLIP_MODE_BOUNDARY | Clip to the component's boundary area.<br><!--Device-ARKUI_CONTENT_CLIP_MODE_BOUNDARY--><!--Device-ARKUI_CONTENT_CLIP_MODE_BOUNDARY-End--> |
| ARKUI_CONTENT_CLIP_MODE_SAFE_AREA | Clip to the safe area configured for the component.<br><!--Device-ARKUI_CONTENT_CLIP_MODE_SAFE_AREA--><!--Device-ARKUI_CONTENT_CLIP_MODE_SAFE_AREA-End--> |

### ArkUI_ScrollNestedMode

```c
enum ArkUI_ScrollNestedMode
```

**Description**

Enumerates nested scrolling modes.

<!--Device-enum ArkUI_ScrollNestedMode--><!--Device-enum ArkUI_ScrollNestedMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_NESTED_MODE_SELF_ONLY = 0 | The scrolling is contained within the component, and no scroll chaining occurs, that is, the parent component does not scroll when the component scrolling reaches the boundary.<br><!--Device-ARKUI_SCROLL_NESTED_MODE_SELF_ONLY = 0--><!--Device-ARKUI_SCROLL_NESTED_MODE_SELF_ONLY = 0-End--> |
| ARKUI_SCROLL_NESTED_MODE_SELF_FIRST | The component scrolls first, and when it hits the boundary, the parent component scrolls. When the parent component hits the boundary, its edge effect is displayed. If no edge effect is specified for the parent component, the edge effect of the child component is displayed instead.<br><!--Device-ARKUI_SCROLL_NESTED_MODE_SELF_FIRST--><!--Device-ARKUI_SCROLL_NESTED_MODE_SELF_FIRST-End--> |
| ARKUI_SCROLL_NESTED_MODE_PARENT_FIRST | The parent component scrolls first, and when it hits the boundary, the component scrolls. When the component hits the boundary, its edge effect is displayed. If no edge effect is specified for the component, the edge effect of the parent component is displayed instead.<br><!--Device-ARKUI_SCROLL_NESTED_MODE_PARENT_FIRST--><!--Device-ARKUI_SCROLL_NESTED_MODE_PARENT_FIRST-End--> |
| ARKUI_SCROLL_NESTED_MODE_PARALLEL | The component and its parent component scroll at the same time. When both the component and its parent component hit the boundary, the edge effect of the component is displayed. If no edge effect is specified for the component, the edge effect of the parent component is displayed instead.<br><!--Device-ARKUI_SCROLL_NESTED_MODE_PARALLEL--><!--Device-ARKUI_SCROLL_NESTED_MODE_PARALLEL-End--> |

### ArkUI_ScrollEdge

```c
enum ArkUI_ScrollEdge
```

**Description**

Enumerates the edges to which the component scrolls.

<!--Device-enum ArkUI_ScrollEdge--><!--Device-enum ArkUI_ScrollEdge-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_EDGE_TOP = 0 | Top edge in the vertical direction.<br><!--Device-ARKUI_SCROLL_EDGE_TOP = 0--><!--Device-ARKUI_SCROLL_EDGE_TOP = 0-End--> |
| ARKUI_SCROLL_EDGE_BOTTOM | Bottom edge in the vertical direction.<br><!--Device-ARKUI_SCROLL_EDGE_BOTTOM--><!--Device-ARKUI_SCROLL_EDGE_BOTTOM-End--> |
| ARKUI_SCROLL_EDGE_START | Start position in the horizontal direction.<br><!--Device-ARKUI_SCROLL_EDGE_START--><!--Device-ARKUI_SCROLL_EDGE_START-End--> |
| ARKUI_SCROLL_EDGE_END | End position in the horizontal direction.<br><!--Device-ARKUI_SCROLL_EDGE_END--><!--Device-ARKUI_SCROLL_EDGE_END-End--> |

### ArkUI_ScrollAlignment

```c
enum ArkUI_ScrollAlignment
```

**Description**

Enumerates how the list item to scroll to is aligned with the container.

<!--Device-enum ArkUI_ScrollAlignment--><!--Device-enum ArkUI_ScrollAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_ALIGNMENT_START = 0 | The start edge of the list item is flush with the start edge of the container.<br><!--Device-ARKUI_SCROLL_ALIGNMENT_START = 0--><!--Device-ARKUI_SCROLL_ALIGNMENT_START = 0-End--> |
| ARKUI_SCROLL_ALIGNMENT_CENTER | The list item is centered along the main axis of the container.<br><!--Device-ARKUI_SCROLL_ALIGNMENT_CENTER--><!--Device-ARKUI_SCROLL_ALIGNMENT_CENTER-End--> |
| ARKUI_SCROLL_ALIGNMENT_END | The end edge of the list item is flush with the end edge of the container.<br><!--Device-ARKUI_SCROLL_ALIGNMENT_END--><!--Device-ARKUI_SCROLL_ALIGNMENT_END-End--> |
| ARKUI_SCROLL_ALIGNMENT_AUTO | The list item is automatically aligned. If the item is fully contained within the display area, no adjustment is performed. Otherwise, the item is aligned so that its start or end edge is flush with the start or end edge of the container, whichever requires a shorter scrolling distance.<br><!--Device-ARKUI_SCROLL_ALIGNMENT_AUTO--><!--Device-ARKUI_SCROLL_ALIGNMENT_AUTO-End--> |

### ArkUI_ScrollState

```c
enum ArkUI_ScrollState
```

**Description**

Enumerates the scrolling states.

<!--Device-enum ArkUI_ScrollState--><!--Device-enum ArkUI_ScrollState-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_STATE_IDLE = 0 | Idle. The container enters this state when an API in the controller is used to scroll the container or when the scrollbar is dragged.<br><!--Device-ARKUI_SCROLL_STATE_IDLE = 0--><!--Device-ARKUI_SCROLL_STATE_IDLE = 0-End--> |
| ARKUI_SCROLL_STATE_SCROLL | Scrolling. The container enters this state when the user drags the container to scroll.<br><!--Device-ARKUI_SCROLL_STATE_SCROLL--><!--Device-ARKUI_SCROLL_STATE_SCROLL-End--> |
| ARKUI_SCROLL_STATE_FLING | Inertial scrolling. The container enters this state when inertial scrolling occurs or when the container bounces back after being released from a fling.<br><!--Device-ARKUI_SCROLL_STATE_FLING--><!--Device-ARKUI_SCROLL_STATE_FLING-End--> |

### ArkUI_ScrollSource

```c
enum ArkUI_ScrollSource
```

**Description**

Enumerates scroll sources.

<!--Device-enum ArkUI_ScrollSource--><!--Device-enum ArkUI_ScrollSource-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SCROLL_SOURCE_DRAG = 0 | Finger dragging.<br><!--Device-ARKUI_SCROLL_SOURCE_DRAG = 0--><!--Device-ARKUI_SCROLL_SOURCE_DRAG = 0-End--> |
| ARKUI_SCROLL_SOURCE_FLING | Inertia scrolling after finger dragging.<br><!--Device-ARKUI_SCROLL_SOURCE_FLING--><!--Device-ARKUI_SCROLL_SOURCE_FLING-End--> |
| ARKUI_SCROLL_SOURCE_EDGE_EFFECT | EdgeEffect.Spring for boundary crossing.<br><!--Device-ARKUI_SCROLL_SOURCE_EDGE_EFFECT--><!--Device-ARKUI_SCROLL_SOURCE_EDGE_EFFECT-End--> |
| ARKUI_SCROLL_SOURCE_OTHER_USER_INPUT | User input other than dragging, such as mouse wheel and keyboard events.<br><!--Device-ARKUI_SCROLL_SOURCE_OTHER_USER_INPUT--><!--Device-ARKUI_SCROLL_SOURCE_OTHER_USER_INPUT-End--> |
| ARKUI_SCROLL_SOURCE_SCROLL_BAR | Scrollbar dragging.<br><!--Device-ARKUI_SCROLL_SOURCE_SCROLL_BAR--><!--Device-ARKUI_SCROLL_SOURCE_SCROLL_BAR-End--> |
| ARKUI_SCROLL_SOURCE_SCROLL_BAR_FLING | Inertial scrolling after scrollbar dragging.<br><!--Device-ARKUI_SCROLL_SOURCE_SCROLL_BAR_FLING--><!--Device-ARKUI_SCROLL_SOURCE_SCROLL_BAR_FLING-End--> |
| ARKUI_SCROLL_SOURCE_SCROLLER | Scrolling by the scroll controller (without animation).<br><!--Device-ARKUI_SCROLL_SOURCE_SCROLLER--><!--Device-ARKUI_SCROLL_SOURCE_SCROLLER-End--> |
| ARKUI_SCROLL_SOURCE_ANIMATION | Scrolling by the scroll controller (with animation).<br><!--Device-ARKUI_SCROLL_SOURCE_ANIMATION--><!--Device-ARKUI_SCROLL_SOURCE_ANIMATION-End--> |

### OH_ArkUI_FastScrollMode

```c
enum OH_ArkUI_FastScrollMode
```

**Description**

The optional optimization mode is invoked each time the enumeration scrolls to the specified index.<br> This mode only works in scrolling of the driving picture. When this mode is omitted, OH_ARKUI_FAST_SCROLL_MODE_NONE is used to retain the original behavior of the component. via [NODE_LIST_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), [NODE_GRID_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), or [NODE_WATER_FLOW_SCROLL_TO_INDEX](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) .value[4].i32 Sets the desired mode. This parameter is valid only when.value[1].i32 is set to 1. WaterFlow also requires the [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode) layout mode. This optimization is supported by List, Grid, and WaterFlow with sliding window layout mode. Retained sub-items include sub-assemblies in the viewport at the beginning and end of the animation, sub-assemblies needed to determine the actual layout of the target, and cross-row and cross-column items that intersect the target viewport.<br>

> **Note: * *
>
> - When the scrolling distance is large and the jump is triggered, the system usually scrolls continuously from
> the starting position for about 2 screens, then jumps to a position about 2 screens from the final stop position,
> and continues to scroll to the final position. A screen refers to the length of the visible area of the scrolling
> component in the scrolling direction.
> - Skip creation or measurement only for the above skipped scroll path; Subcomponents that need to be displayed in
> two consecutive scrolls are still created and measured as needed. The actual creation and measurement range is
> also affected by factors such as alignment, extra offset, and subassembly size, and is not fixed to 4 screens.
> - Fast scrolling does not guarantee that every subcomponent on the scroll path is traversed and displayed.
> - When a value that is not defined in this enumeration is transferred to.value[4].i32, the
> OH_ARKUI_FAST_SCROLL_MODE_NONE is used. Fast scrolling optimization is not enabled. Other scrolling parameters
> still take effect according to the original rules.<br> For Grid, cross-row and cross-column information for target and intermediate items may not be determined at the beginning of the scrolling. OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE can create intermediate GridItems on demand to obtain this information; OH_AKUI_FAST_SCroll_MODE_SKIP_CREATE_AND_MEASURE requires complete and accurate span information to be provided in advance via [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode), as detailed below. This requirement does not apply to OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE and OH_ARKUI_FAST_SCROLL_MODE_NONE.<br> When using OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE, if there are children that have not been created and have an unknown span, you need to pass the [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md) Configure the complete row/column span to ensure that the information can be obtained before the corresponding subitem is created. Configure the irregular subitem index through [OH_ArkUI_GridLayoutOptions_SetIrregularIndexes()](capi-grid-h.md#oh_arkui_gridlayoutoptions_setirregularindexes), Provide their spans via [OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetirregularsizebyindexcallback) and comply with the requirements of these interfaces; Custom positioning is subject to the location and span requirements of [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback). Apply the configuration through [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback), and then set [NODE_GRID_LAYOUT_OPTIONS](capi-arkui-nodeattributetype.md#arkui_nodeattributetype). Span information should cover all row and column items that occupy rows and columns that affect the target position, including intermediate items outside the target viewport; Do not only provide the span of the target item, and each span must be consistent with the actual content. This requirement is specific to the occupied row and column, and does not require that the measured pixel size be known in advance.<br> This mode only supports inputs that meet the above span prerequisites. When a span is missing or inconsistent with the actual content, scrolling results are not guaranteed and are not automatically demoted to another mode. Rollover requests do not synchronously return arrival results or span missing errors. OH_ARKUI_FAST_SCroll_MODE_NONE and OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE do not add the above span requirements.<br> *

<!--Device-enum OH_ArkUI_FastScrollMode--><!--Device-enum OH_ArkUI_FastScrollMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_FAST_SCROLL_MODE_NONE = 0 | In this call, fast scrolling optimization is not enabled and the original scrolling behavior of the component is used.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_FAST_SCROLL_MODE_NONE = 0--><!--Device-OH_ARKUI_FAST_SCROLL_MODE_NONE = 0-End--> |
| OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE = 1 | Skip the measurement of the intermediate subcomponents that are not required for the actual display and determine the actual layout of the target. An assembly can create an intermediate subassembly to confirm the row and column it occupies. This method is applicable to the scenario where both ListItem and ListItemGroup exist in a multi-column list. ListItem occupies a column in a row, and ListItemGroup occupies an entire row. The row where the target index is located needs to be determined based on the subcomponent type. For Grid, you can create an intermediate GridItem as needed to confirm its cross-row or cross-column information.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE = 1--><!--Device-OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE = 1-End--> |
| OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE = 2 | Skip the creation and measurement of intermediate subassemblies that are not required for the actual display and to determine the actual layout of the target. This function is not applicable to the scenario where both ListItem and ListItemGroup exist in a multi-column list. In this scenario, use OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE. This mode is recommended for WaterFlow that uses the sliding window layout mode. In this layout mode, the WaterFlow does not depend on intermediate subcomponents for locating a target FlowItem, but the OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE still creates intermediate subcomponents along the way, which causes unnecessary creation overhead. For Grid, if the cross-row and cross-column information of the target item or intermediate item is not determined, provide complete and accurate span information in advance through [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md). Otherwise, scrolling to the target position is not guaranteed and will not automatically degrade to another mode.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE = 2--><!--Device-OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE = 2-End--> |


