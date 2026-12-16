# Scrollable Container Component

## Overview

Enumerates the attribute types that can be set by ArkUI on the native side.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**Header file**: [native_node.h](capi-native-node-h.md)

### NODE_WATER_FLOW_SCROLL_TO_INDEX

```c
NODE_WATER_FLOW_SCROLL_TO_INDEX
```

**Description**

Slide to the specified index. When smooth scrolling is enabled and fast scrolling optimization is not enabled, all items that pass through are loaded and layout calculations are performed. Performance problems may occur when a large number of items are loaded. Starting with API version 26.1.0, the fast scrolling mode can be set using.value[4]?.i32, Reduce the creation or measurement overhead of intermediate subcomponents. As the attribute setting method parameter [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) The format is as follows:<br> **Attribute Setting Method Parameter [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.value[0].i32 Index value of the target element in the current container. </li> <li>.value[1]?.i32: indicates whether there is a dynamic effect when you slide to the index value of a list item in the list. The value 1 indicates that there is a dynamic effect, and the value 0 indicates that there is no dynamic effect. Default value: 0. </li> <li>.value[2]?.i32 specifies the alignment between the element to be moved and the current container. The parameter type is [ArkUI_ScrollAlignment](capi-scroll-h.md#arkui_scrollalignment). Default value: [ARKUI_SCROLL_ALIGNMENT_START](capi-scroll-h.md#arkui_scrollalignment) .</li> <li>.value[3]?.f32 Additional offset after sliding to the target element. The default value is 0. The unit is px. If the value is positive, an additional offset is made to the bottom. If the value is negative, an additional offset is made to the top. This parameter is supported since API version 23. </li> <li>.value[4]?.i32 Fast scrolling mode. The parameter type is [OH_ArkUI_FastScrollMode](capi-scroll-h.md#oh_arkui_fastscrollmode). This parameter is valid only when.value[1]?.i32 is set to 1(startup effect) and the layout mode is [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode). When this parameter is set to [OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE](capi-scroll-h.md#oh_arkui_fastscrollmode), the measurement of the intermediate subcomponent is skipped. When set to [OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE](capi-scroll-h.md#oh_arkui_fastscrollmode), the creation and measurement of intermediate subcomponents are skipped. Default value: [OH_ARKUI_FAST_SCROLL_MODE_NONE](capi-scroll-h.md#oh_arkui_fastscrollmode). The behavior is the same as that when this parameter is not set. Value range: 0, 1, or 2. If the value is out of this range, press [OH_ARKUI_FAST_SCROLL_MODE_NONE](capi-scroll-h.md#oh_arkui_fastscrollmode), Fast scrolling optimization is not enabled. Other scrolling parameters still take effect according to the original rules. Start version: 26.1.0. </li> </ul><br>

> **Description: * *
>
> - The fast scrolling mode takes effect only in [ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW](capi-water-flow-h.md#arkui_waterflowlayoutmode) layout mode.
> In other layout modes, the scrolling mode is still the same.
> - The fast scrolling mode does not change the meaning of the target index and alignment mode. When the startup
> function is not enabled, the system still jumps in the original way.
> - When the fast scrolling mode takes effect,.value[3]?.f32 is converted based on the default length unit of the
> node(vp by default). If this parameter is not set to take effect, the processing is the same as that of API
> versions earlier than 26.1.0. The actual offset of the same value may be different in the two cases. Pay
> attention to this when switching the fast scrolling mode.<br> *

<!--Device-NODE_WATER_FLOW_SCROLL_TO_INDEX--><!--Device-NODE_WATER_FLOW_SCROLL_TO_INDEX-End-->

**Since**: 12

### NODE_WATER_FLOW_SET_HEADER

```c
NODE_WATER_FLOW_SET_HEADER = 1010015
```

**Description**

Sets the head display component of the waterfall component. The head is shown at the beginning of the main axis, participating in the total size of the waterfall flow and the rollable boundary. When the header size changes, the total size and scrollable range are updated accordingly. Interfaces for setting, resetting, and obtaining attributes are supported.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The parameter type is [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md), which is used as the header display component of the waterfall component. Default value: nullptr. </li> </ul> **Return value of the attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) object of the display component as the head of the Waterfall Flow component. </li> </ul>

<!--Device-NODE_WATER_FLOW_SET_HEADER = 1010015--><!--Device-NODE_WATER_FLOW_SET_HEADER = 1010015-End-->

**Since**: 26.1.0

### NODE_WATER_FLOW_SET_FOOTER

```c
NODE_WATER_FLOW_SET_FOOTER = 1010016
```

**Description**

Sets the tail display component of the waterfall component. The tail is shown at the end of the main axis, participating in the total size of the waterfall flow and the rollable boundary. When the tail size changes, the total size and scrollable range are updated accordingly. Interfaces for setting, resetting, and obtaining attributes are supported.<br> The priority of this attribute is higher than that of [NODE_WATER_FLOW_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype). If both of them are set, the end of this attribute takes effect, and [NODE_WATER_FLOW_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) does not take effect.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The parameter type is [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md), which is used as the tail display component of the waterfall component. Default value: nullptr. </li> </ul> **Return value of the attribute obtaining method[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)format: * * <ul> <li>.object as the [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) object of the display component as the tail of the Waterfall Flow component. </li> </ul>

<!--Device-NODE_WATER_FLOW_SET_FOOTER = 1010016--><!--Device-NODE_WATER_FLOW_SET_FOOTER = 1010016-End-->

**Since**: 26.1.0

### NODE_WATER_FLOW_STICKY

```c
NODE_WATER_FLOW_STICKY = 1010017
```

**Description**

For the head display assembly set by [NODE_WATER_FLOW_SET_HEADER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) and the tail display assembly set by [NODE_WATER_FLOW_SET_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), set whether the head is ceiling-mounted and whether the tail is bottom-mounted. This parameter is valid only when the head or tail display component is set. Interfaces for setting, resetting, and obtaining attributes are supported.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.value[0].i32: ceiling and bottom styles of the head and tail display components. The parameter type is [ArkUI_StickyStyle](capi-list-h.md#arkui_stickystyle). Default value: ARKUI_STICKY_ FLIGHT_NONE. </li> </ul> **Return value of the attribute obtaining method[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)format: * * <ul> <li>.value[0].i32: ceiling and bottom styles of the head and tail display components. The parameter type is [ArkUI_StickyStyle](capi-list-h.md#arkui_stickystyle). </li> </ul>

<!--Device-NODE_WATER_FLOW_STICKY = 1010017--><!--Device-NODE_WATER_FLOW_STICKY = 1010017-End-->

**Since**: 26.1.0

### NODE_GRID_SCROLL_TO_INDEX

```c
NODE_GRID_SCROLL_TO_INDEX = 1013014
```

**Description**

Slide to the specified index. When the fast scrolling mode is not enabled, the startup effect loads and measures the intermediate subcomponents that pass through. Performance may be affected when Grid contains a large number of subcomponents.<br> **Attribute Setting Method Parameter [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.value[0].i32 Index value of the target element in the current container. The valid range is from 0 to the number of subcomponents minus one. Other index values do not trigger index scrolling. </li> <li>.value[1]?.i32 Sets whether there is a motion effect when sliding to the target element. The value 1 indicates that there is a motion effect, and the value 0 indicates that there is no motion effect. Default value: 0. </li> <li>.value[2]?.i32 specifies the alignment mode between the target element to be moved and the current container. The parameter type is [ArkUI_ScrollAlignment](capi-scroll-h.md#arkui_scrollalignment). Default value: RKUI_SCroll_ALIGNMENT_AUTO. </li> <li>.value[3]?.f32 Additional offset after sliding to the target element. The default value is 0. The unit is px. If the value is positive, an additional offset is made to the bottom. If the value is negative, an additional offset is made to the top. </li> <li>.value[4]?.i32 fast scrolling mode. The parameter type is [OH_ArkUI_FastScrollMode](capi-scroll-h.md#oh_arkui_fastscrollmode). This parameter is supported in API version 26.1.0 and later versions. Default value: OH_ARKUI_FAST_SCROLL_MODE_NONE. This parameter is valid only when.value[1] or.i32 is set to 1. If this parameter is omitted, an invalid value is transferred, or the function is not enabled, the original scrolling behavior is retained. This mode takes effect only for the current call. </li> </ul> When setting.value[4], you need to provide.value[0] to.value[4] and set item.size to at least 5. The default values for.value[1] to.value[3] are 0, RKUI_SCroll_ALIGNMENT_AUTO, and 0, respectively.<br> For Grid, special row and column positions are expressed by [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md). OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE cannot discover explicit locations that are set only when cold children are created; This restriction does not affect OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE and OH_ARKUI_FAST_SCROLL_MODE_NONE.<br> When the OH_ARKUI_FAST_SCROLL_MODE_SKIP_CREATE_AND_MEASURE is used, if there are subitems that have not been created and have an unknown span, you need to configure the complete row and column span by calling [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md) before requesting scrolling to ensure that the information can be obtained before the subitems are created. Configure irregular subitem indexes through [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md), provide their spans through [OH_ArkUI_GridLayoutOptions_SetIrregularIndexes()](capi-grid-h.md#oh_arkui_gridlayoutoptions_setirregularindexes), and comply with the requirements of these interfaces. Custom positioning must comply with the location and span requirements of [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback). Apply the configuration through [OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback), and then set [NODE_GRID_LAYOUT_OPTIONS](capi-arkui-nodeattributetype.md#arkui_nodeattributetype). The span information must cover all row and column items that occupy rows and columns and affect the target position, including intermediate items outside the target viewport. Do not only provide the span of the target item, and each span must be consistent with the actual content. This requirement is specific to the occupied row and column, and does not require that the measured pixel size be known in advance.<br> This mode only supports inputs that meet the above span prerequisites. When a span is missing or inconsistent with the actual content, scrolling results are not guaranteed and are not automatically demoted to another mode. Rollover requests do not synchronously return arrival results or span missing errors. The preceding span requirements are not added to OH_ARKUI_FAST_SCROLL_MODE_NONE and OH_ARKUI_FAST_SCROLL_MODE_SKIP_MEASURE.<br> Set NODE_GRID_SCroll_TO_INDEX. If a success is returned, the attribute request is accepted, the target index is not verified, and the scrolling is complete.<br> *

<!--Device-NODE_GRID_SCROLL_TO_INDEX = 1013014--><!--Device-NODE_GRID_SCROLL_TO_INDEX = 1013014-End-->

**Since**: 23


