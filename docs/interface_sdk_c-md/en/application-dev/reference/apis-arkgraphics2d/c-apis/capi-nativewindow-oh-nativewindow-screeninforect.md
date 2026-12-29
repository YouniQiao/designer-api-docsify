# OH_NativeWindow_ScreenInfoRect

```c
typedef struct OH_NativeWindow_ScreenInfoRect {...} OH_NativeWindow_ScreenInfoRect
```

## Overview

Rectangular area in the screen coordinate system, which is described by the coordinate of the upper left corner and the width and height. The unit is pixel(px).

<!--Device-struct OH_NativeWindow_ScreenInfoRect {...}--><!--Device-struct OH_NativeWindow_ScreenInfoRect {...}-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 26.1.0

**Related module**: [NativeWindow](capi-arkgraphics2d-nativewindow.md)

**Header file**: [external_window.h](capi-external-window-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int32_t x | X-axis coordinate of a matrix object. The coordinate origin is the upper left corner of the screen, and the X-axis right is positive.<br>**Since**: 26.1.0<br><!--Device-int32_t x--><!--Device-int32_t x-End--> |
| int32_t y | Indicates the Y-axis coordinate of a matrix object. The coordinate origin is the upper left corner of the screen, and the Y-axis downward is positive.<br>**Since**: 26.1.0<br><!--Device-int32_t y--><!--Device-int32_t y-End--> |
| int32_t w | The width of the rectangular object.<br>**Since**: 26.1.0<br><!--Device-int32_t w--><!--Device-int32_t w-End--> |
| int32_t h | The height of the rectangular object.<br>**Since**: 26.1.0<br><!--Device-int32_t h--><!--Device-int32_t h-End--> |


