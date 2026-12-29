# native_buffer.h

## Overview

Defines the functions for obtaining and using the NativeBuffer. Provides capabilities such as native buffer creation and allocation, reference counting management, ION memory mapping, attribute configuration and query, color space and metadata setting, and cross-process serialization transmission. It applies to scenarios such as graphics rendering, image processing, and cross-process buffer sharing, helping developers efficiently manage graphics data and prevent memory leakage.

**Library**: libnative_buffer.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Related module**: [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) | OH_NativeBuffer_Config | Attribute configuration of OH_NativeBuffer, which is used to apply for a new OH_NativeBuffer instance or query the attributes of an existing instance. |
| [OH_NativeBuffer_Plane](capi-oh-nativebuffer-oh-nativebuffer-plane.md) | OH_NativeBuffer_Plane | Information about the format of a single image plane. |
| [OH_NativeBuffer_Planes](capi-oh-nativebuffer-oh-nativebuffer-planes.md) | OH_NativeBuffer_Planes | Image plane format information of OH_NativeBuffer. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_NativeBuffer_Usage](#oh_nativebuffer_usage) | OH_NativeBuffer_Usage | Usage of OH_NativeBuffer. |
| [OH_NativeBuffer_ColorGamut](#oh_nativebuffer_colorgamut) | OH_NativeBuffer_ColorGamut | Color gamut of OH_NativeBuffer. |

### Functions

| Name | Description |
| -- | -- |
| [OH_NativeBuffer\* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config\* config)](#oh_nativebuffer_alloc) | Create an OH_NativeBuffer instance through OH_NativeBuffer_Config. A new OH_NativeBuffer instance is generated each time you call OH_NativeBuffer_Config. This interface must be used together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_Reference(OH_NativeBuffer \*buffer)](#oh_nativebuffer_reference) | Increase the value of reference counting of the OH_NativeBuffer object by 1. This interface must be used together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer \*buffer)](#oh_nativebuffer_unreference) | The value of reference counting of the OH_NativeBuffer object is decreased by 1. When the reference count is 0, the NativeBuffer object is destructed. This interface is a non-thread-safe interface. |
| [void OH_NativeBuffer_GetConfig(OH_NativeBuffer \*buffer, OH_NativeBuffer_Config\* config)](#oh_nativebuffer_getconfig) | Obtains the attributes of OH_NativeBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_Map(OH_NativeBuffer \*buffer, void \*\*virAddr)](#oh_nativebuffer_map) | Map the ION memory corresponding to OH_NativeBuffer to the process space. Note that the usage of OH_NativeBuffer that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. For the OH_NativeBuffer applied for through [OH_NativeBuffer_Alloc()](capi-native-buffer-h.md#oh_nativebuffer_alloc), ensure that the config.usage parameter contains NativeBUFFER_USAGE_CPU_READ. For OH_NativeBuffer converted by [OH_NativeBuffer_FromNativeWindowBuffer()](capi-native-buffer-h.md#oh_nativebuffer_fromnativewindowbuffer), ensure that the value of USAGE set by [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt) contains NativeBUFFER_USAGE_CPU_READ before the original OH_NativeWindowBuffer is applied. This interface must be used together with the [OH_NativeBuffer_Unmap()](capi-native-buffer-h.md#oh_nativebuffer_unmap) interface. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer \*buffer)](#oh_nativebuffer_unmap) | Remove the ION memory corresponding to OH_NativeBuffer from the process space. This interface is a non-thread-safe interface. |
| [uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer \*buffer)](#oh_nativebuffer_getseqnum) | Obtains the sequence number of the OH_NativeBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer \*buffer, void \*\*virAddr, OH_NativeBuffer_Planes \*outPlanes)](#oh_nativebuffer_mapplanes) | Map the multi-channel ION memory corresponding to OH_NativeBuffer to the process space. Note that the usage of OH_NativeBuffer that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer \*nativeWindowBuffer, OH_NativeBuffer \*\*buffer)](#oh_nativebuffer_fromnativewindowbuffer) | Converts an OHNativeWindowBuffer instance to an OH_NativeBuffer instance. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer \*buffer, OH_NativeBuffer_ColorSpace colorSpace)](#oh_nativebuffer_setcolorspace) | Sets color space attributes for OH_NativeBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer \*buffer, OH_NativeBuffer_ColorSpace \*colorSpace)](#oh_nativebuffer_getcolorspace) | Obtains the OH_NativeBuffer color space attribute. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer \*buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativebuffer_setmetadatavalue) | Sets the metadata attribute value for OH_NativeBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer \*buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativebuffer_getmetadatavalue) | Obtains the value of the OH_NativeBuffer metadata attribute. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer \*buffer, int32_t fenceFd, void \*\*virAddr)](#oh_nativebuffer_mapwaitfence) | Map the ION memory corresponding to [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) to the process space, permanently blocking the incoming fenceFd. If the interface is successfully invoked, the interface is not blocked. If the input fenceFd is abnormal, the interface is not blocked. If the interface returns OK, the system closes fenceFd. You do not need to close fenceFd. Otherwise, you need to close fenceFd. This interface must be used together with the [OH_NativeBuffer_Unmap()](capi-native-buffer-h.md#oh_nativebuffer_unmap) interface. Note that the usage of [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer\* buffer, OHIPCParcel\* parcel)](#oh_nativebuffer_writetoparcel) | Writes the OH_NativeBuffer object to the IPC serialization object. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel\* parcel, OH_NativeBuffer\*\* buffer)](#oh_nativebuffer_readfromparcel) | Reads the OH_NativeBuffer object from the IPC serialization object. This API creates an OH_NativeBuffer. When the OH_NativeBuffer object is used up, developers need to use this API together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) API. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool\* isSupported)](#oh_nativebuffer_issupported) | Check whether the system supports the input [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) configuration information, including the width, height, format, and usage. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer\* buffer, void\*\* virAddr, OH_NativeBuffer_Config\* config)](#oh_nativebuffer_mapandgetconfig) | Map the multi-channel ION memory corresponding to OH_NativeBuffer to the process space, and obtain OH_NativeBuffer_Config corresponding to OH_NativeBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer \*buffer, const char \*name)](#oh_nativebuffer_setdmabuffername) | Sets the name of the DMA buffer corresponding to OH_NativeBuffer, which is used to locate the buffer source during memory leakage check. A DMA buffer(Direct Memory Access buffer, direct memory access buffer) is a memory that allows shared access between multiple processes and multiple hardware. The graphics buffer corresponding to OH_NativeBuffer is allocated based on the kernel DMA-BUF mechanism. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeBuffer_GetScreenInfo(OH_NativeBuffer \*buffer, OH_NativeBuffer_ScreenInfoRect \*currentFrameRect, OH_NativeBuffer_ScreenInfoRect \*originalRect, float \*angle)](#oh_nativebuffer_getscreeninfo) | Obtains the frame-by-frame screen information recorded on [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md). The screen information is set by the production end on the window where the buffer is generated. The screen information is written through the [OH_NATIVEWINDOW_SET_SCREEN_INFO](capi-external-window-h.md#nativewindowoperation) opcode of the [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt) interface and written to the corresponding buffer along with the frame when [OH_NativeWindow_NativeWindowFlushBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowflushbuffer) is called. |

## Enum type description

### OH_NativeBuffer_Usage

```c
enum OH_NativeBuffer_Usage
```

**Description**

Usage of OH_NativeBuffer.

<!--Device-enum OH_NativeBuffer_Usage--><!--Device-enum OH_NativeBuffer_Usage-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 10

| Enum item | Description |
| -- | -- |
| NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0) | The CPU is readable.<br><!--Device-NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0)--><!--Device-NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0)-End--> |
| NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1) | The CPU is writable.<br><!--Device-NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1)--><!--Device-NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1)-End--> |
| NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3) | Direct memory access buffer.<br><!--Device-NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3)--><!--Device-NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3)-End--> |
| NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5) | Indicates the media memory area cache.<br>**Since**: 20<br><!--Device-NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5)--><!--Device-NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5)-End--> |
| NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8) | The GPU is writable.<br>**Since**: 12<br><!--Device-NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8)--><!--Device-NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8)-End--> |
| NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9) | GPU readable.<br>**Since**: 12<br><!--Device-NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9)--><!--Device-NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9)-End--> |
| NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16) | The CPU can be mapped directly.<br>**Since**: 12<br><!--Device-NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16)--><!--Device-NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16)-End--> |
| NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18) | 512-byte alignment.<br>**Since**: 12<br><!--Device-NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18)--><!--Device-NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18)-End--> |

### OH_NativeBuffer_ColorGamut

```c
enum OH_NativeBuffer_ColorGamut
```

**Description**

Color gamut of OH_NativeBuffer.

<!--Device-enum OH_NativeBuffer_ColorGamut--><!--Device-enum OH_NativeBuffer_ColorGamut-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

| Enum item | Description |
| -- | -- |
| NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0 | Default gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0--><!--Device-NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0-End--> |
| NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1 | Standard BT601 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1--><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1-End--> |
| NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2 | Standard BT709 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2--><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3 | DCI P3 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3-End--> |
| NATIVEBUFFER_COLOR_GAMUT_SRGB = 4 | Indicates the SRGB color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_SRGB = 4--><!--Device-NATIVEBUFFER_COLOR_GAMUT_SRGB = 4-End--> |
| NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5 | Adobe RGB color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5--><!--Device-NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6 | Display P3 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7 | BT2020 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8 | BT2100 PQ color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9 | BT2100 HLG color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10 | Display BT2020 color gamut format.<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10-End--> |


## Function description

### OH_NativeBuffer_Alloc()

```c
OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)
```

**Description**

Create an OH_NativeBuffer instance through OH_NativeBuffer_Config. A new OH_NativeBuffer instance is generated each time you call OH_NativeBuffer_Config. This interface must be used together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)--><!--Device-OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | [in] Pointer to the [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) type. It is used to set the attributes of OH_NativeBuffer, including the width, height, format, and usage. |

**Returns**:

| Type | Description |
| -- | -- |
| OH_NativeBuffer\* | If the creation is successful, a pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) structure instance is returned. Otherwise, NULL is returned. |

### OH_NativeBuffer_Reference()

```c
int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)
```

**Description**

Increase the value of reference counting of the OH_NativeBuffer object by 1. This interface must be used together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_Unreference()

```c
int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)
```

**Description**

The value of reference counting of the OH_NativeBuffer object is decreased by 1. When the reference count is 0, the NativeBuffer object is destructed. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_GetConfig()

```c
void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)
```

**Description**

Obtains the attributes of OH_NativeBuffer. This interface is a non-thread-safe interface.

<!--Device-void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)--><!--Device-void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | [out] A pointer to [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md), which is used to receive the attributes of OH_NativeBuffer. |

### OH_NativeBuffer_Map()

```c
int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)
```

**Description**

Map the ION memory corresponding to OH_NativeBuffer to the process space. Note that the usage of OH_NativeBuffer that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. For the OH_NativeBuffer applied for through [OH_NativeBuffer_Alloc()](capi-native-buffer-h.md#oh_nativebuffer_alloc), ensure that the config.usage parameter contains NativeBUFFER_USAGE_CPU_READ. For OH_NativeBuffer converted by [OH_NativeBuffer_FromNativeWindowBuffer()](capi-native-buffer-h.md#oh_nativebuffer_fromnativewindowbuffer), ensure that the value of USAGE set by [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt) contains NativeBUFFER_USAGE_CPU_READ before the original OH_NativeWindowBuffer is applied. This interface must be used together with the [OH_NativeBuffer_Unmap()](capi-native-buffer-h.md#oh_nativebuffer_unmap) interface. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)--><!--Device-int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| void \*\*virAddr | [out] A secondary pointer that points to the address of the virtual memory mapped to the current process. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When buffer or virAddr is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When memory mapping fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_Unmap()

```c
int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)
```

**Description**

Remove the ION memory corresponding to OH_NativeBuffer from the process space. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When memory mapping fails to be canceled, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_GetSeqNum()

```c
uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)
```

**Description**

Obtains the sequence number of the OH_NativeBuffer. This interface is a non-thread-safe interface.

<!--Device-uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)--><!--Device-uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Returns the unique sequence number of the corresponding OH_NativeBuffer. |

### OH_NativeBuffer_MapPlanes()

```c
int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)
```

**Description**

Map the multi-channel ION memory corresponding to OH_NativeBuffer to the process space. Note that the usage of OH_NativeBuffer that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)--><!--Device-int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| void \*\*virAddr | [out] A secondary pointer that points to the address of the virtual memory mapped to the current process. |
| [OH_NativeBuffer_Planes](capi-oh-nativebuffer-oh-nativebuffer-planes.md) \*outPlanes | [out] A pointer to all image plane format information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When buffer, virAddr, or outPlanes is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is not initialized, [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When memory mapping fails or image plane information fails to be obtained, [NATIVE_ERROR_HDI_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the internal display buffer fails to be obtained, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_FromNativeWindowBuffer()

```c
int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)
```

**Description**

Converts an OHNativeWindowBuffer instance to an OH_NativeBuffer instance. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)--><!--Device-int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| OHNativeWindowBuffer \*nativeWindowBuffer | [in] A pointer to the [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) instance. |
| OH_NativeBuffer \*\*buffer | [out] A secondary pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the nativeWindowBuffer or buffer is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the conversion fails(*buffer is a null pointer), [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_SetColorSpace()

```c
int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)
```

**Description**

Sets color space attributes for OH_NativeBuffer. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)--><!--Device-int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| OH_NativeBuffer_ColorSpace colorSpace | [in] color space set for OH_NativeBuffer. The value is obtained from [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is null or the colorSpace is not supported, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the HDI interface does not support the color space, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the color space fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_GetColorSpace()

```c
int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)
```

**Description**

Obtains the OH_NativeBuffer color space attribute. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)--><!--Device-int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| OH_NativeBuffer_ColorSpace \*colorSpace | [out] color space set for OH_NativeBuffer. The value is obtained from [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer or colorSpace is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the HDI interface fails to be invoked, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When obtaining the color space fails or the color space cannot be identified, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_SetMetadataValue()

```c
int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**Description**

Sets the metadata attribute value for OH_NativeBuffer. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| OH_NativeBuffer_MetadataKey metadataKey | [in] Metadata type of OH_NativeBuffer. The value is obtained from [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| int32_t size | [in] uint8_t vector size. For details about the value range, see [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| uint8_t \*metadata | [in] Pointer to the uint8_t vector. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the buffer or metadata is a null pointer, the size is less than or equal to 0 or greater than 3000, the metadataKey is OH_HDR_METADATA_TYPE, and the type is not supported, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When metadataKey is not supported or metadata fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the HDI interface does not support the metadata, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_GetMetadataValue()

```c
int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**Description**

Obtains the value of the OH_NativeBuffer metadata attribute. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| OH_NativeBuffer_MetadataKey metadataKey | [in] Metadata type of OH_NativeBuffer. The value is obtained from [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| int32_t \*size | [out] size of the uint8_t vector. For details about the value range, see [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| uint8_t \*\*metadata | [out] Level-2 pointer to the uint8_t vector. After the interface is successfully called, the caller must release the pointer by using delete[]. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When buffer, metadata, or size is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned when metadataKey is not supported, metadata is empty, metadata type cannot be identified, or memory copy fails. </li> <li>If the HDI interface does not support the metadata, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_MapWaitFence()

```c
int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)
```

**Description**

Map the ION memory corresponding to [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) to the process space, permanently blocking the incoming fenceFd. If the interface is successfully invoked, the interface is not blocked. If the input fenceFd is abnormal, the interface is not blocked. If the interface returns OK, the system closes fenceFd. You do not need to close fenceFd. Otherwise, you need to close fenceFd. This interface must be used together with the [OH_NativeBuffer_Unmap()](capi-native-buffer-h.md#oh_nativebuffer_unmap) interface. Note that the usage of [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) that invokes this interface must contain the [NATIVEBUFFER_USAGE_CPU_READ](capi-native-buffer-h.md#oh_nativebuffer_usage) attribute. Otherwise, stability problems may occur. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)--><!--Device-int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| int32_t fenceFd | [in] File descriptor handle, which is used for concurrent synchronization control. |
| void \*\*virAddr | [out] A second-level pointer that points to the address of the virtual memory mapped to the current process. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When buffer or virAddr is a null pointer or fenceFd is less than 0, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When memory mapping fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_WriteToParcel()

```c
int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)
```

**Description**

Writes the OH_NativeBuffer object to the IPC serialization object. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)--><!--Device-int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer\* buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) instance. |
| [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md)\* parcel | [out] A pointer to the [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md) structure instance, which is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is null, parcel is null, or parcel is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the IPC fails to send messages, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the bottom-layer interface fails to be invoked, [NATIVE_ERROR_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_ReadFromParcel()

```c
int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)
```

**Description**

Reads the OH_NativeBuffer object from the IPC serialization object. This API creates an OH_NativeBuffer. When the OH_NativeBuffer object is used up, developers need to use this API together with the [OH_NativeBuffer_Unreference()](capi-native-buffer-h.md#oh_nativebuffer_unreference) API. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)--><!--Device-int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md)\* parcel | [in] A pointer to the [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md) structure instance. |
| OH_NativeBuffer\*\* buffer | [out] A level-2 pointer pointing to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) structure instance, which is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When parcel is null, invalid, or buffer is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When deserialization fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_IsSupported()

```c
int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)
```

**Description**

Check whether the system supports the input [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) configuration information, including the width, height, format, and usage. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)--><!--Device-int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) config | [in] OH_NativeBuffer_Config structure instance. |
| bool\* isSupported | [out] The value true indicates that the system supports the input OH_NativeBuffer_Config configuration. The value false indicates that the system does not support the input OH_NativeBuffer_Config configuration and is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When isSupported is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_MapAndGetConfig()

```c
int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)
```

**Description**

Map the multi-channel ION memory corresponding to OH_NativeBuffer to the process space, and obtain OH_NativeBuffer_Config corresponding to OH_NativeBuffer. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)--><!--Device-int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer\* buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) structure instance. |
| void\*\* virAddr | [out] A level-2 pointer to the address of the virtual memory mapped to the current process, which is used as an output parameter. |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | [out] A pointer to the [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) structure instance, which is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When buffer, virAddr, or config is a null pointer, or conversion to SurfaceBuffer fails, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When memory mapping fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_SetDmaBufferName()

```c
int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)
```

**Description**

Sets the name of the DMA buffer corresponding to OH_NativeBuffer, which is used to locate the buffer source during memory leakage check. A DMA buffer(Direct Memory Access buffer, direct memory access buffer) is a memory that allows shared access between multiple processes and multiple hardware. The graphics buffer corresponding to OH_NativeBuffer is allocated based on the kernel DMA-BUF mechanism. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)--><!--Device-int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] A pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) structure instance. |
| const char \*name | [in] Name of the input DMA buffer. The value must start with a letter and contain only letters and digits. The length cannot exceed 64 bytes. <!--RP1-->Development board <!--RP1End--> supports a maximum of 31 bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer or name is a null pointer, the name is empty or exceeds the length limit, the name contains invalid characters, the buffer handle is invalid, or the file descriptor is invalid, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When setting the DMA buffer name fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeBuffer_GetScreenInfo()

```c
int32_t OH_NativeBuffer_GetScreenInfo(OH_NativeBuffer *buffer, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)
```

**Description**

Obtains the frame-by-frame screen information recorded on [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md). The screen information is set by the production end on the window where the buffer is generated. The screen information is written through the [OH_NATIVEWINDOW_SET_SCREEN_INFO](capi-external-window-h.md#nativewindowoperation) opcode of the [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt) interface and written to the corresponding buffer along with the frame when [OH_NativeWindow_NativeWindowFlushBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowflushbuffer) is called.

<!--Device-int32_t OH_NativeBuffer_GetScreenInfo(OH_NativeBuffer *buffer, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)--><!--Device-int32_t OH_NativeBuffer_GetScreenInfo(OH_NativeBuffer *buffer, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeBuffer

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_NativeBuffer \*buffer | [in] Pointer to the [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) structure. |
| OH_NativeBuffer_ScreenInfoRect \*currentFrameRect | [out] Pointer to the [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) structure, which is used to return the offset and size of the valid region of the current frame in the buffer. |
| OH_NativeBuffer_ScreenInfoRect \*originalRect | [out] Pointer to the [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) structure, which is used to return the offset and size of the original picture in the buffer in the screen coordinate system. |
| float \*angle | [out] It is used to return the rotation angle of the current frame relative to the original picture. The unit is degree(°). The default value is -1.0, indicating that the rotation angle is not set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | When the screen information is obtained successfully, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned.<br> When buffer, currentFrameRect, originalRect, or angle is NULL, <br> Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). |


