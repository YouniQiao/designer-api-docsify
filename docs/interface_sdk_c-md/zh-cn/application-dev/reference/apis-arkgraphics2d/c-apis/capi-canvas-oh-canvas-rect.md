# OH_Canvas_Rect

```c
typedef struct OH_Canvas_Rect {...} OH_Canvas_Rect
```

## 概述

用于画布绘制操作的矩形结构体。 用于指定具有位置和尺寸的矩形区域。

<!--Device-struct OH_Canvas_Rect {...}--><!--Device-struct OH_Canvas_Rect {...}-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing.Slim

**起始版本：** 26.1.0

**相关模块：** [Canvas](capi-arkgraphics2d-canvas.md)

**所在头文件：** [canvas_api.h](capi-canvas-api-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int16_t x | 矩形左上角的 X 坐标，单位为像素，相对于画布左上角。<br>**起始版本：** 26.1.0<br><!--Device-int16_t x--><!--Device-int16_t x-End--> |
| int16_t y | 矩形左上角的Y坐标，单位为像素，相对于画布左上角。<br>**起始版本：** 26.1.0<br><!--Device-int16_t y--><!--Device-int16_t y-End--> |
| uint16_t width | 矩形宽度，以像素为单位。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t width--><!--Device-uint16_t width-End--> |
| uint16_t height | 矩形高度，以像素为单位。<br>**起始版本：** 26.1.0<br><!--Device-uint16_t height--><!--Device-uint16_t height-End--> |


