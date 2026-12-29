# OH_NativeBuffer_ScreenInfoRect

```c
typedef struct OH_NativeBuffer_ScreenInfoRect {...} OH_NativeBuffer_ScreenInfoRect
```

## 概述

屏幕坐标系下的矩形区域，由左上角坐标和宽高描述，单位为像素（px）。

<!--Device-struct OH_NativeBuffer_ScreenInfoRect {...}--><!--Device-struct OH_NativeBuffer_ScreenInfoRect {...}-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 26.1.0

**相关模块：** [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**所在头文件：** [buffer_common.h](capi-buffer-common-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int32_t x | 矩形对象的X轴坐标，坐标原点为屏幕左上角，X轴向右为正。<br>**起始版本：** 26.1.0<br><!--Device-int32_t x--><!--Device-int32_t x-End--> |
| int32_t y | 矩形对象的Y轴坐标，坐标原点为屏幕左上角，Y轴向下为正。<br>**起始版本：** 26.1.0<br><!--Device-int32_t y--><!--Device-int32_t y-End--> |
| int32_t w | 矩形对象的宽度。<br>**起始版本：** 26.1.0<br><!--Device-int32_t w--><!--Device-int32_t w-End--> |
| int32_t h | 矩形对象的高度。<br>**起始版本：** 26.1.0<br><!--Device-int32_t h--><!--Device-int32_t h-End--> |


