# OH_NativeBuffer_ScreenInfoRect

```c
typedef struct OH_NativeBuffer_ScreenInfoRect {...} OH_NativeBuffer_ScreenInfoRect
```

## Overview

Rectangular area in the screen coordinate system, which is described by the coordinate of the upper left corner and the width and height. The unit is pixel(px).

<!--Device-struct OH_NativeBuffer_ScreenInfoRect {...}--><!--Device-struct OH_NativeBuffer_ScreenInfoRect {...}-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 26.1.0

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**Header file**: [buffer_common.h](capi-buffer-common-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int32_t x | X-axis coordinate of a rectangular object. The coordinate origin is the upper left corner of the screen, and the X-axis right is positive.<br>**Since**: 26.1.0<br><!--Device-int32_t x--><!--Device-int32_t x-End--> |
| int32_t y | Y-axis coordinate of a rectangular object. The coordinate origin is the upper left corner of the screen, and the Y-axis downward is positive.<br>**Since**: 26.1.0<br><!--Device-int32_t y--><!--Device-int32_t y-End--> |
| int32_t w | The width of the rectangular object.<br>**Since**: 26.1.0<br><!--Device-int32_t w--><!--Device-int32_t w-End--> |
| int32_t h | Height of the rectangular object.<br>**Since**: 26.1.0<br><!--Device-int32_t h--><!--Device-int32_t h-End--> |


