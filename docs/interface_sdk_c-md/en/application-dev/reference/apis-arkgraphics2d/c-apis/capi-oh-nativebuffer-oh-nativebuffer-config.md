# OH_NativeBuffer_Config

```c
typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config
```

## Overview

Attribute configuration of OH_NativeBuffer, which is used to apply for a new OH_NativeBuffer instance or query the attributes of an existing instance.

<!--Device-typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config--><!--Device-typedef struct OH_NativeBuffer_Config {...} OH_NativeBuffer_Config-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

**Header file**: [native_buffer.h](capi-native-buffer-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| int32_t width | Width in pixels.<br><!--Device-int32_t width--><!--Device-int32_t width-End--> |
| int32_t height | Height in pixels.<br><!--Device-int32_t height--><!--Device-int32_t height-End--> |
| int32_t format | Pixel format. For details, see [OH_NativeBuffer_Format](capi-buffer-common-h.md#oh_nativebuffer_format) enumeration.<br><!--Device-int32_t format--><!--Device-int32_t format-End--> |
| int32_t usage | Function description of the buffer. For details, see [OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage) enumeration.<br><!--Device-int32_t usage--><!--Device-int32_t usage-End--> |
| int32_t stride | Output parameter, indicating the step of the local window buffer, in bytes.<br>**Since**: 10<br><!--Device-int32_t stride--><!--Device-int32_t stride-End--> |


