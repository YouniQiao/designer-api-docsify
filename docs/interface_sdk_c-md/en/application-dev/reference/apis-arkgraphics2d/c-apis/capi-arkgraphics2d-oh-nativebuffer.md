# OH_NativeBuffer

## Overview

Provides the NativeBuffer function. Through the interfaces provided by the, you can apply for, use, query attributes, and release shared memory.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

## Files

| Name | Description |
| -- | -- |
| [buffer_common.h](capi-buffer-common-h.md) | Provides common type definitions for the NativeBuffer module, including enumeration definitions such as color space, metadata type, pixel format, and conversion type. The definitions are used for buffer configuration and management in graphics processing. Support for multiple color space standards(such as BT601, BT709, BT2020, and P3) and pixel formats(such as RGB, YUV, and RGBA) are applicable to graphics scenarios that require flexible configuration of buffer attributes, such as video encoding and decoding, image processing, and camera preview, helping developers implement compatible conversion and efficient processing between different formats. |
| [native_buffer.h](capi-native-buffer-h.md) | Defines the functions for obtaining and using the NativeBuffer. Provides capabilities such as native buffer creation and allocation, reference counting management, ION memory mapping, attribute configuration and query, color space and metadata setting, and cross-process serialization transmission. It applies to scenarios such as graphics rendering, image processing, and cross-process buffer sharing, helping developers efficiently manage graphics data and prevent memory leakage. |
