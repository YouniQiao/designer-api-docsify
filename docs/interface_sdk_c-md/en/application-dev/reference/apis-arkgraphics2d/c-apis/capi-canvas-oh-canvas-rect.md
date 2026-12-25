# OH_Canvas_Rect

```c
typedef struct OH_Canvas_Rect {...} OH_Canvas_Rect
```

## Overview

Defines the rectangle struct for canvas drawing operations. It specifies a rectangular area with a position and size.

<!--Device-struct OH_Canvas_Rect {...}--><!--Device-struct OH_Canvas_Rect {...}-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**Since**: 26.1.0

**Related module**: [Canvas](capi-arkgraphics2d-canvas.md)

**Header file**: [canvas_api.h](capi-canvas-api-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int16_t x | X coordinate of the upper left corner of the rectangle, in pixels, relative to the upper left corner of the canvas.<br>**Since**: 26.1.0<br><!--Device-int16_t x--><!--Device-int16_t x-End--> |
| int16_t y | Y coordinate of the upper left corner of the rectangle, in pixels, relative to the upper left corner of the canvas.<br>**Since**: 26.1.0<br><!--Device-int16_t y--><!--Device-int16_t y-End--> |
| uint16_t width | Width of the rectangle, in pixels.<br>**Since**: 26.1.0<br><!--Device-uint16_t width--><!--Device-uint16_t width-End--> |
| uint16_t height | Height of the rectangle, in pixels.<br>**Since**: 26.1.0<br><!--Device-uint16_t height--><!--Device-uint16_t height-End--> |


