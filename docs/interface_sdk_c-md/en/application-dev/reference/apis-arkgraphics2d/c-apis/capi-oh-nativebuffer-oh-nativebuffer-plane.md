# OH_NativeBuffer_Plane

```c
typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane
```

## Overview

Information about the format of a single image plane.

<!--Device-typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane--><!--Device-typedef struct OH_NativeBuffer_Plane {...} OH_NativeBuffer_Plane-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**Header file**: [native_buffer.h](capi-native-buffer-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint64_t offset | Offset of the image plane, in bytes.<br><!--Device-uint64_t offset--><!--Device-uint64_t offset-End--> |
| uint32_t rowStride | Distance from the first value in a row to the first value in the next row of an image, in bytes.<br><!--Device-uint32_t rowStride--><!--Device-uint32_t rowStride-End--> |
| uint32_t columnStride | Distance from the first value in a column of an image to the first value in the next column, in bytes.<br><!--Device-uint32_t columnStride--><!--Device-uint32_t columnStride-End--> |


