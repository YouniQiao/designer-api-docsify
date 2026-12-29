# OH_NativeBuffer_Plane

```c
typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane
```

## 概述

单个图像平面格式信息。

<!--Device-typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane--><!--Device-typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**相关模块：** [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**所在头文件：** [native_buffer.h](capi-native-buffer-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint64_t offset | 图像平面的偏移量，单位为Byte。<br><!--Device-uint64_t offset--><!--Device-uint64_t offset-End--> |
| uint32_t rowStride | 从图像一行的第一个值到下一行的第一个值的距离，单位为Byte。<br><!--Device-uint32_t rowStride--><!--Device-uint32_t rowStride-End--> |
| uint32_t columnStride | 从图像一列的第一个值到下一列的第一个值的距离，单位为Byte。<br><!--Device-uint32_t columnStride--><!--Device-uint32_t columnStride-End--> |


