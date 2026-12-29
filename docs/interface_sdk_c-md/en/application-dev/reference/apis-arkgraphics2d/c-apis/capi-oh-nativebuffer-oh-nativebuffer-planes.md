# OH_NativeBuffer_Planes

```c
typedef struct OH_NativeBuffer_Planes {...} OH_NativeBuffer_Planes
```

## Overview

Image plane format information of OH_NativeBuffer.

<!--Device-typedef struct OH_NativeBuffer_Planes {...} OH_NativeBuffer_Planes--><!--Device-typedef struct OH_NativeBuffer_Planes {...} OH_NativeBuffer_Planes-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**Header file**: [native_buffer.h](capi-native-buffer-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t planeCount | Number of different planes.<br><!--Device-uint32_t planeCount--><!--Device-uint32_t planeCount-End--> |
| [OH_NativeBuffer_Plane](capi-oh-nativebuffer-oh-nativebuffer-plane.md) planes[4] | Image plane format information array.<br><!--Device-OH_NativeBuffer_Plane planes[4]--><!--Device-OH_NativeBuffer_Plane planes[4]-End--> |


