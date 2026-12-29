# external_window.h

## Overview

Defines functions for obtaining and using NativeWindow. Based on the producer-consumer model, NativeWindow manages the application, writing, and consumption of graphics buffers through buffer queues. Developers apply for OHNativeWindowBuffer through OHNativeWindow, write content to the buffer, and send the content to the buffer queue for consumers to use. For details, see Native Window Development Guide(C/C++)](docroot://graphics/native-window-guidelines.md).

**Library**: libnative_window.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Related module**: [NativeWindow](capi-arkgraphics2d-nativewindow.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [Region](capi-nativewindow-region.md) | Region | Indicates the rectangular area(dirty area) where the contents of the local window OHNativeWindow need to be updated. |
| [OH_NativeWindow_ScreenInfoRect](capi-nativewindow-oh-nativewindow-screeninforect.md) | OH_NativeWindow_ScreenInfoRect | Rectangular area in the screen coordinate system, which is described by the coordinate of the upper left corner and the width and height. The unit is pixel(px). |
| [OHHDRMetaData](capi-nativewindow-ohhdrmetadata.md) | OHHDRMetaData | Definition of the HDR metadata structure. |
| [OHExtDataHandle](capi-nativewindow-ohextdatahandle.md) | OHExtDataHandle | Defines the extended data handle structure. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [NativeWindowOperation](#nativewindowoperation) | NativeWindowOperation | Indicates the operation code in the function OH_NativeWindow_NativeWindowHandleOpt. |
| [OHScalingMode](#ohscalingmode) | OHScalingMode | Zoom mode.(Deprecated) |
| [OHScalingModeV2](#ohscalingmodev2) | OHScalingModeV2 | Enumeration of the rendering scaling mode. The display effect of each enumerated item in the following table is implemented based on the [ARKUI_RENDER_FIT_RESIZE_FILL](../../apis-arkui/c-apis/capi-native-type-visual-h.md#arkui_renderfit) enumerated value of [ArkUI_RenderFit](../../apis-arkui/c-apis/capi-native-type-visual-h.md#arkui_renderfit). If this parameter is set to another enumerated value of ArkUI_RenderFit, the actual display effect of the buffer may be different from that described in the following table. |
| [OHHDRMetadataKey](#ohhdrmetadatakey) | OHHDRMetadataKey | Enumerates HDR metadata keywords.(Deprecated) |
| [OHSurfaceSource](#ohsurfacesource) | OHSurfaceSource | Local window content source type enumeration. |

### Functions

| Name | Description |
| -- | -- |
| [OHNativeWindow\* OH_NativeWindow_CreateNativeWindow(void\* pSurface)](#oh_nativewindow_createnativewindow) | Creates an OHNativeWindow instance. Each call produces a new OHNativeWindow instance. Note: This interface is unavailable and can be created using [OH_NativeImage_AcquireNativeWindow()](capi-native-image-h.md#oh_nativeimage_acquirenativewindow) or XComponent.<br> *(Deprecated) |
| [void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow\* window)](#oh_nativewindow_destroynativewindow) | The value of reference counting of the OHNativeWindow object is decreased by 1. When the reference count is 0, the OHNativeWindow object is destructed. This interface is a non-thread-safe interface. |
| [OHNativeWindowBuffer\* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void\* pSurfaceBuffer)](#oh_nativewindow_createnativewindowbufferfromsurfacebuffer) | Creates an OHNativeWindowBuffer instance. Each call will generate a new OHNativeWindowBuffer instance. Note: This interface is unavailable and is replaced by [OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer()](capi-external-window-h.md#oh_nativewindow_createnativewindowbufferfromnativebuffer).<br> *(Deprecated) |
| [OHNativeWindowBuffer\* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer\* nativeBuffer)](#oh_nativewindow_createnativewindowbufferfromnativebuffer) | Creates an OHNativeWindowBuffer instance. Each call will generate a new OHNativeWindowBuffer instance. This interface must be used together with the [OH_NativeWindow_DestroyNativeWindowBuffer()](capi-external-window-h.md#oh_nativewindow_destroynativewindowbuffer) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer\* buffer)](#oh_nativewindow_destroynativewindowbuffer) | The value of reference counting of the OHNativeWindowBuffer object is decreased by 1. When the reference count is 0, the OHNativeWindowBuffer object is destructed. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd)](#oh_nativewindow_nativewindowrequestbuffer) | Apply for an OHNativeWindowBuffer through the OHNativeWindow object for content production. Before calling this MPI, you need to set the width and height of OHNativeWindow by calling [SET_BUFFER_GEOMETRY](capi-external-window-h.md#nativewindowoperation). If the width and height are not set, the default width and height set on the consumer end are used. This interface must be used together with the [OH_NativeWindow_NativeWindowFlushBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowflushbuffer) interface. Otherwise, the memory will be used up. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer, int fenceFd, Region region)](#oh_nativewindow_nativewindowflushbuffer) | Use the OHNativeWindow to place the OHNativeWindowBuffer of the produced content back to the buffer queue for content consumption. The system closes fenceFd. You do not need to close fenceFd. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd, float matrix[16])](#oh_nativewindow_getlastflushedbuffer) | Obtains the OHNativeWindowBuffer that is sent back to the buffer queue last time from the OHNativeWindow.(Deprecated) |
| [int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowabortbuffer) | The OHNativeWindow returns the previously applied OHNativeWindowBuffer to the buffer queue for next application. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow \*window, int code, ...)](#oh_nativewindow_nativewindowhandleopt) | Sets or obtains the attributes of the OHNativeWindow, including the width, height, and content format. This interface is a non-thread-safe interface. <p><strong>API Description</strong> <strong>Performance Description</strong> <p> By default, the window buffer in the current operating system is accessed through the CPU. If the application does not need to use the CPU to access the window buffer data, you can actively disable the CPU access to improve energy efficiency and reduce power consumption. </p><p>For details about how to optimize the power consumption of the read and write operations of the data buffer, see [How to Disable the CPU Access Window Buffer to Reduce Power Consumption](https://developer.huawei.com/consumer/cn/doc/doccenter-dev-faq/faqs-arkgraphics-2d-14). </p> </p> |
| [BufferHandle \*OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer \*buffer)](#oh_nativewindow_getbufferhandlefromnative) | Obtain the BufferHandle pointer of the buffer through OHNativeWindowBuffer. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeObjectReference(void \*obj)](#oh_nativewindow_nativeobjectreference) | Add a NativeObject reference counting. This interface must be used together with the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeObjectUnreference(void \*obj)](#oh_nativewindow_nativeobjectunreference) | Reduce the reference counting of a native object. When the reference count is reduced to 0, the native object is destructed. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetNativeObjectMagic(void \*obj)](#oh_nativewindow_getnativeobjectmagic) | Obtains the MagicId of the NativeObject. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow \*window, uint32_t sequence, OHScalingMode scalingMode)](#oh_nativewindow_nativewindowsetscalingmode) | Sets the ScalingMode of the OHNativeWindow.(Deprecated) |
| [int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow \*window, uint32_t sequence, int32_t size, const OHHDRMetaData \*metaData)](#oh_nativewindow_nativewindowsetmetadata) | Sets the OHNativeWindow metadata.(Deprecated) |
| [int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow \*window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t \*metaData)](#oh_nativewindow_nativewindowsetmetadataset) | Sets the metadata set of the OHNativeWindow.(Deprecated) |
| [int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow \*window, const OHExtDataHandle \*handle)](#oh_nativewindow_nativewindowsettunnelhandle) | Set TunnelHandle for OHNativeWindow. Note: API version 10 and later versions are discarded and no substitute API is provided.<br> *(Deprecated) |
| [int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowattachbuffer) | Add the OHNativeWindowBuffer to the OHNativeWindow. The number of buffers is limited by the configured buffer queue size. This interface must be used together with the [OH_NativeWindow_NativeWindowDetachBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowdetachbuffer) interface. Otherwise, memory management may be disordered. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow \*window, OHNativeWindowBuffer \*buffer)](#oh_nativewindow_nativewindowdetachbuffer) | Detach the OHNativeWindowBuffer from the OHNativeWindow. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow \*window, uint64_t \*surfaceId)](#oh_nativewindow_getsurfaceid) | Obtain the corresponding surfaceId through OHNativeWindow. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow \*\*window)](#oh_nativewindow_createnativewindowfromsurfaceid) | Create an OHNativeWindow based on surfaceId. This interface must be used together with the [OH_NativeWindow_DestroyNativeWindow()](capi-external-window-h.md#oh_nativewindow_destroynativewindow) interface. Otherwise, memory leakage occurs. If the OHNativeWindow is released concurrently, you need to use [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference) and OH_NativeWindow_NativeObjectUnreference() to increase and decrease reference counting by 1 for the OHNativeWindow. The surface obtained by using surfaceId must be created in the current process and cannot be obtained across processes. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow \*window, OHScalingModeV2 scalingMode)](#oh_nativewindow_nativewindowsetscalingmodev2) | Sets the rendering scaling mode of the OHNativeWindow. This interface is a non-thread-safe interface. |
| [void OH_NativeWindow_SetBufferHold(OHNativeWindow \*window)](#oh_nativewindow_setbufferhold) | The single-frame buffer mechanism is enabled. A frame is buffered in advance and the display is delayed to smooth the frame rate fluctuation. After this function is enabled, the system reserves a frame buffer as the buffer. The frame is displayed on the screen after a display period. When extra-long frames or uneven frames occur in subsequent rendering, the buffered frames can be used to fill in blanks to reduce frame freezing. It is recommended that this function be invoked before a rendering peak is expected to occur to establish buffer protection. The cache takes effect only once and automatically expires after being consumed. To continuously protect the cache, you need to invoke this interface again. Applies to scenarios that require high frame rate stability, such as games, animations, and complex UI rendering. However, one-frame display delay is introduced.(For example, when the refresh rate is 60hz, the display is delayed by 16.6ms.). It is not recommended that this function be used in high-interaction real-time scenarios. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow \*window, OHIPCParcel \*parcel)](#oh_nativewindow_writetoparcel) | Writes the window object to the IPC serialized object. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel \*parcel, OHNativeWindow \*\*window)](#oh_nativewindow_readfromparcel) | Reads the window object from the IPC serialized object. This interface creates an OHNativeWindow. When the window object is used up, developers need to use this interface together with the [OH_NativeWindow_DestroyNativeWindow()](capi-external-window-h.md#oh_nativewindow_destroynativewindow) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow \*window, OHNativeWindowBuffer \*\*buffer, int \*fenceFd, float matrix[16])](#oh_nativewindow_getlastflushedbufferv2) | Obtains the last OHNativeWindow buffer sent back to the buffer queue from the OHNativeWindow. The difference between this interface and OH_NativeWindow_GetLastFlushedBuffer() is that the matrix is different. This interface must be used together with the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow \*window, OH_NativeBuffer_ColorSpace colorSpace)](#oh_nativewindow_setcolorspace) | Sets color space properties for OHNativeWindow. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow \*window, OH_NativeBuffer_ColorSpace \*colorSpace)](#oh_nativewindow_getcolorspace) | Obtains the OHNativeWindow color space attribute. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativewindow_setmetadatavalue) | Sets the metadata property value for OHNativeWindow. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativewindow_getmetadatavalue) | Obtains the value of the OHNativeWindow metadata attribute. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_CleanCache(OHNativeWindow \*window)](#oh_nativewindow_cleancache) | Clears the OHNativeWindowBuffer cache in the OHNativeWindow. Before using this API to clear the cache, ensure that the OHNativeWindowBuffer has been successfully applied for by calling the [OH_NativeWindow_NativeWindowRequestBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowrequestbuffer) API. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow \*window, uint32_t allocBufferCnt)](#oh_nativewindow_preallocbuffers) | Apply for multiple OHNativeWindowBuffer blocks in advance through the OHNativeWindow object for content production. Before calling this MPI, you need to set the width and height of OHNativeWindow by calling [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt). This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_LockBuffer(OHNativeWindow\* window, Region region, OHNativeWindowBuffer\*\* buffer)](#oh_nativewindow_lockbuffer) | Apply for an OHNativeWindowBuffer through the OHNativeWindow object for content production and lock the OHNativeWindowBuffer. This interface must be used together with the [OH_NativeWindow_UnlockAndFlushBuffer()](capi-external-window-h.md#oh_nativewindow_unlockandflushbuffer) interface. After this interface is invoked to lock the OHNativeWindowBuffer, you need to invoke the OH_NativeWindow_UnlockAndFlushBuffer() interface to unlock the OHNativeWindowBuffer. If this API is invoked to lock the OHNativeWindowBuffer repeatedly, an error code indicating that the operation is invalid is returned. This API supports direct rendering of images by reading and writing the memory on the CPU. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow\* window)](#oh_nativewindow_unlockandflushbuffer) | Use the OHNativeWindow to place the OHNativeWindowBuffer of the generated content back to the buffer queue for content consumption and unlock the OHNativeWindowBuffer. This interface must be used together with the [OH_NativeWindow_LockBuffer()](capi-external-window-h.md#oh_nativewindow_lockbuffer) interface. If this API is invoked to unlock the OHNativeWindowBuffer repeatedly, an error code indicating that the operation is invalid is returned. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativewindow_set3dmetadatavalue) | Sets the 3D metadata attribute value for OHNativeWindow. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow \*window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativewindow_get3dmetadatavalue) | Obtains the 3D metadata attribute value of OHNativeWindow. This interface is a non-thread-safe interface. |

## Enum type description

### NativeWindowOperation

```c
enum NativeWindowOperation
```

**Description**

Indicates the operation code in the function OH_NativeWindow_NativeWindowHandleOpt.

<!--Device-enum NativeWindowOperation--><!--Device-enum NativeWindowOperation-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

| Enum item | Description |
| -- | -- |
| SET_BUFFER_GEOMETRY | set native window buffer geometry, variable parameter in function is [in] int32_t width, [in] int32_t height<br><!--Device-SET_BUFFER_GEOMETRY--><!--Device-SET_BUFFER_GEOMETRY-End--> |
| GET_BUFFER_GEOMETRY | get native window buffer geometry, variable parameter in function is [out] int32_t *height, [out] int32_t *width<br><!--Device-GET_BUFFER_GEOMETRY--><!--Device-GET_BUFFER_GEOMETRY-End--> |
| GET_FORMAT | get native window buffer format, variable parameter in function is [out] int32_t *format, the enumeration value refers to [OH_NativeBuffer_Format](capi-buffer-common-h.md#oh_nativebuffer_format).<br><!--Device-GET_FORMAT--><!--Device-GET_FORMAT-End--> |
| SET_FORMAT | set native window buffer format, variable parameter in function is [in] int32_t format, the enumeration value refers to [OH_NativeBuffer_Format](capi-buffer-common-h.md#oh_nativebuffer_format).<br><!--Device-SET_FORMAT--><!--Device-SET_FORMAT-End--> |
| GET_USAGE | get native window buffer usage, variable parameter in function is [out] uint64_t *usage, the enumeration value refers to [OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage).<br><!--Device-GET_USAGE--><!--Device-GET_USAGE-End--> |
| SET_USAGE | set native window buffer usage, variable parameter in function is [in] uint64_t usage, the enumeration value refers to [OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage).<br><!--Device-SET_USAGE--><!--Device-SET_USAGE-End--> |
| SET_STRIDE | set native window buffer stride, variable parameter in function is [in] int32_t stride.<br>**Deprecated**: 16<br><!--Device-SET_STRIDE--><!--Device-SET_STRIDE-End--> |
| GET_STRIDE | get native window buffer stride, variable parameter in function is [out] int32_t *stride.<br>**Deprecated**: 16<br>**Replaced by**: Use [OH_NativeWindow_GetBufferHandleFromNative()](capi-external-window-h.md#oh_nativewindow_getbufferhandlefromnative) to get a BufferHandleand from a buffer and then retrieve the stride from the [BufferHandle](capi-nativewindow-bufferhandle.md). <br><!--Device-GET_STRIDE--><!--Device-GET_STRIDE-End--> |
| SET_SWAP_INTERVAL | set native window buffer swap interval, variable parameter in function is [in] int32_t interval.<br><!--Device-SET_SWAP_INTERVAL--><!--Device-SET_SWAP_INTERVAL-End--> |
| GET_SWAP_INTERVAL | get native window buffer swap interval, variable parameter in function is [out] int32_t *interval.<br><!--Device-GET_SWAP_INTERVAL--><!--Device-GET_SWAP_INTERVAL-End--> |
| SET_TIMEOUT | set the timeout in milliseconds when the native window requests a buffer, the default value is 3000 milliseconds when not set, variable parameter in function is [in] int32_t timeout, in milliseconds.<br><!--Device-SET_TIMEOUT--><!--Device-SET_TIMEOUT-End--> |
| GET_TIMEOUT | get the timeout in milliseconds when the native window requests a buffer, the default value is 3000 milliseconds when not set, variable parameter in function is [out] int32_t *timeout, in milliseconds.<br><!--Device-GET_TIMEOUT--><!--Device-GET_TIMEOUT-End--> |
| SET_COLOR_GAMUT | set native window buffer colorGamut, variable parameter in function is [in] int32_t colorGamut, the enumeration value refers to [OH_NativeBuffer_ColorGamut](capi-native-buffer-h.md#oh_nativebuffer_colorgamut).<br><!--Device-SET_COLOR_GAMUT--><!--Device-SET_COLOR_GAMUT-End--> |
| GET_COLOR_GAMUT | get native window buffer colorGamut, variable parameter in function is [out] int32_t *colorGamut, the enumeration value refers to [OH_NativeBuffer_ColorGamut](capi-native-buffer-h.md#oh_nativebuffer_colorgamut).<br><!--Device-GET_COLOR_GAMUT--><!--Device-GET_COLOR_GAMUT-End--> |
| SET_TRANSFORM | set native window buffer transform, variable parameter in function is [in] int32_t transform, the enumeration value refers to [OH_NativeBuffer_TransformType](capi-buffer-common-h.md#oh_nativebuffer_transformtype).<br><!--Device-SET_TRANSFORM--><!--Device-SET_TRANSFORM-End--> |
| GET_TRANSFORM | get native window buffer transform, variable parameter in function is [out] int32_t *transform, the enumeration value refers to [OH_NativeBuffer_TransformType](capi-buffer-common-h.md#oh_nativebuffer_transformtype).<br><!--Device-GET_TRANSFORM--><!--Device-GET_TRANSFORM-End--> |
| SET_UI_TIMESTAMP | set native window buffer uiTimestamp, variable parameter in function is [in] uint64_t uiTimestamp.<br><!--Device-SET_UI_TIMESTAMP--><!--Device-SET_UI_TIMESTAMP-End--> |
| GET_BUFFERQUEUE_SIZE | get native window bufferqueue size, variable parameter in function is [out] int32_t *size.<br>**Since**: 12<br><!--Device-GET_BUFFERQUEUE_SIZE--><!--Device-GET_BUFFERQUEUE_SIZE-End--> |
| SET_SOURCE_TYPE | set surface source type, variable parameter in function is [in] int32_t sourceType, the enumeration value refers to [OHSurfaceSource](capi-external-window-h.md#ohsurfacesource).<br>**Since**: 12<br><!--Device-SET_SOURCE_TYPE--><!--Device-SET_SOURCE_TYPE-End--> |
| GET_SOURCE_TYPE | get surface source type, variable parameter in function is [out] int32_t *sourceType, the enumeration value refers to [OHSurfaceSource](capi-external-window-h.md#ohsurfacesource).<br>**Since**: 12<br><!--Device-GET_SOURCE_TYPE--><!--Device-GET_SOURCE_TYPE-End--> |
| SET_APP_FRAMEWORK_TYPE | set app framework type, variable parameter in function is [in] char* frameworkType. maximum length is 64 bytes, otherwise the setting fails.<br>**Since**: 12<br><!--Device-SET_APP_FRAMEWORK_TYPE--><!--Device-SET_APP_FRAMEWORK_TYPE-End--> |
| GET_APP_FRAMEWORK_TYPE | get app framework type, variable parameter in function is [out] char** frameworkType.<br>**Since**: 12<br><!--Device-GET_APP_FRAMEWORK_TYPE--><!--Device-GET_APP_FRAMEWORK_TYPE-End--> |
| SET_HDR_WHITE_POINT_BRIGHTNESS | set hdr white point brightness, variable parameter in function is [in] float brightness. the value range is 0.0f to 1.0f.<br>**Since**: 12<br><!--Device-SET_HDR_WHITE_POINT_BRIGHTNESS--><!--Device-SET_HDR_WHITE_POINT_BRIGHTNESS-End--> |
| SET_SDR_WHITE_POINT_BRIGHTNESS | set sdr white point brightness, variable parameter in function is [in] float brightness. the value range is 0.0f to 1.0f.<br>**Since**: 12<br><!--Device-SET_SDR_WHITE_POINT_BRIGHTNESS--><!--Device-SET_SDR_WHITE_POINT_BRIGHTNESS-End--> |
| SET_DESIRED_PRESENT_TIMESTAMP = 24 | Set native window buffer desiredPresentTimestamp, indicates the desired time to present the buffer. Which should be generated by std::chrono::steady_clock in nanoseconds. It is only effective when RenderService is the consumer. The buffer will wait until desiredPresentTimestamp is reached before being consumed and displayed. If multiple buffers reach desiredPresentTimestamp, the earlier buffer will be dropped. This Operation should be called before calling <b>OH_NativeWindow_NativeWindowFlushBuffer</b>. If desiredPresentTimestamp is greater than 1 second of the consumer-provided timestamp, the desiredPresentTimestamp will be ignored. Variable parameter in function is [in] int64_t desiredPresentTimestamp.<br>**Since**: 13<br><!--Device-SET_DESIRED_PRESENT_TIMESTAMP = 24--><!--Device-SET_DESIRED_PRESENT_TIMESTAMP = 24-End--> |
| OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25 | Set dma buffer name, variable parameter in function is [in] const char* name. The dma buffer name string. The name must start with a letter, only contain letters or digits, and be no longer than 64 bytes.<br>**Since**: 26.0.1<br><!--Device-OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25--><!--Device-OH_NATIVEWINDOW_SET_DMABUFFER_NAME = 25-End--> |
| OH_NATIVEWINDOW_SET_SCREEN_INFO = 26 | Set native window screen info, includes current-frame rect, original-in-screen rect and free-form rotation angle in degree. variable parameters in function are [in] const OH_NativeWindow_ScreenInfoRect *currentFrameRect, [in] const OH_NativeWindow_ScreenInfoRect *originalRect, [in] float angle (range 0.0f to 360.0f). Note: the variadic entrypoint always returns GSERROR_OK to the caller; IPC errors are written into the reply parcel by the consumer-side stub but are NOT propagated back through the variadic handler.<br>**Since**: 26.1.0<br><!--Device-OH_NATIVEWINDOW_SET_SCREEN_INFO = 26--><!--Device-OH_NATIVEWINDOW_SET_SCREEN_INFO = 26-End--> |
| OH_NATIVEWINDOW_GET_SCREEN_INFO = 27 | Get native window screen info previously set via SET_SCREEN_INFO. variable parameters in function are [out] OH_NativeWindow_ScreenInfoRect *currentFrameRect, [out] OH_NativeWindow_ScreenInfoRect *originalRect, [out] float *angle. Note: same variadic-return limitation as SET_SCREEN_INFO applies.<br>**Since**: 26.1.0<br><!--Device-OH_NATIVEWINDOW_GET_SCREEN_INFO = 27--><!--Device-OH_NATIVEWINDOW_GET_SCREEN_INFO = 27-End--> |

### OHScalingMode

```c
enum OHScalingMode
```

**Description**

Zoom mode.

<!--Device-enum OHScalingMode--><!--Device-enum OHScalingMode-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Replaced by**: OHScalingModeV2

| Enum item | Description |
| -- | -- |
| OH_SCALING_MODE_FREEZE = 0 | The window contents cannot be updated until a buffer of the window size is received.<br><!--Device-OH_SCALING_MODE_FREEZE = 0--><!--Device-OH_SCALING_MODE_FREEZE = 0-End--> |
| OH_SCALING_MODE_SCALE_TO_WINDOW | The buffer is scaled in 2D to match the window size.<br><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW--><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW-End--> |
| OH_SCALING_MODE_SCALE_CROP | Buffers are uniformly scaled so that the smaller size of the buffer matches the window size.<br><!--Device-OH_SCALING_MODE_SCALE_CROP--><!--Device-OH_SCALING_MODE_SCALE_CROP-End--> |
| OH_SCALING_MODE_NO_SCALE_CROP | The window is cropped to the size of the buffer crop rectangle, and pixels outside the crop rectangle are treated as completely transparent.<br><!--Device-OH_SCALING_MODE_NO_SCALE_CROP--><!--Device-OH_SCALING_MODE_NO_SCALE_CROP-End--> |

### OHScalingModeV2

```c
enum OHScalingModeV2
```

**Description**

Enumeration of the rendering scaling mode. The display effect of each enumerated item in the following table is implemented based on the [ARKUI_RENDER_FIT_RESIZE_FILL](../../apis-arkui/c-apis/capi-native-type-visual-h.md#arkui_renderfit) enumerated value of [ArkUI_RenderFit](../../apis-arkui/c-apis/capi-native-type-visual-h.md#arkui_renderfit). If this parameter is set to another enumerated value of ArkUI_RenderFit, the actual display effect of the buffer may be different from that described in the following table.

<!--Device-enum OHScalingModeV2--><!--Device-enum OHScalingModeV2-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_SCALING_MODE_FREEZE_V2 = 0 | Freezes the window. The window content is not updated until a buffer equal to the window size is received.<br><!--Device-OH_SCALING_MODE_FREEZE_V2 = 0--><!--Device-OH_SCALING_MODE_FREEZE_V2 = 0-End--> |
| OH_SCALING_MODE_SCALE_TO_WINDOW_V2 | The buffer is pulled and scaled to match the window size.<br><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW_V2--><!--Device-OH_SCALING_MODE_SCALE_TO_WINDOW_V2-End--> |
| OH_SCALING_MODE_SCALE_CROP_V2 | The buffer is scaled to the original scale so that the smaller side of the buffer matches the window, and the portion of the longer side beyond the window is considered transparent.<br><!--Device-OH_SCALING_MODE_SCALE_CROP_V2--><!--Device-OH_SCALING_MODE_SCALE_CROP_V2-End--> |
| OH_SCALING_MODE_NO_SCALE_CROP_V2 | Crops the buffer by window size, and pixels outside the crop rectangle are considered completely transparent.<br><!--Device-OH_SCALING_MODE_NO_SCALE_CROP_V2--><!--Device-OH_SCALING_MODE_NO_SCALE_CROP_V2-End--> |
| OH_SCALING_MODE_SCALE_FIT_V2 | The buffer is scaled to the original scale. Preferentially display all buffer contents. If the scale is different from the window scale, fills the unfilled area of the window with the background color. <!--RP1-->Development board <!--RP1End--> does not support this mode.<br><!--Device-OH_SCALING_MODE_SCALE_FIT_V2--><!--Device-OH_SCALING_MODE_SCALE_FIT_V2-End--> |

### OHHDRMetadataKey

```c
enum OHHDRMetadataKey
```

**Description**

Enumerates HDR metadata keywords.

<!--Device-enum OHHDRMetadataKey--><!--Device-enum OHHDRMetadataKey-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

| Enum item | Description |
| -- | -- |
| OH_METAKEY_RED_PRIMARY_X = 0 | X coordinate of the red primary color.<br><!--Device-OH_METAKEY_RED_PRIMARY_X = 0--><!--Device-OH_METAKEY_RED_PRIMARY_X = 0-End--> |
| OH_METAKEY_RED_PRIMARY_Y = 1 | Y coordinate of the red primary color.<br><!--Device-OH_METAKEY_RED_PRIMARY_Y = 1--><!--Device-OH_METAKEY_RED_PRIMARY_Y = 1-End--> |
| OH_METAKEY_GREEN_PRIMARY_X = 2 | X coordinate of the green primary color.<br><!--Device-OH_METAKEY_GREEN_PRIMARY_X = 2--><!--Device-OH_METAKEY_GREEN_PRIMARY_X = 2-End--> |
| OH_METAKEY_GREEN_PRIMARY_Y = 3 | Indicates the Y coordinate of the green primary color.<br><!--Device-OH_METAKEY_GREEN_PRIMARY_Y = 3--><!--Device-OH_METAKEY_GREEN_PRIMARY_Y = 3-End--> |
| OH_METAKEY_BLUE_PRIMARY_X = 4 | Indicates the X coordinate of the blue base color.<br><!--Device-OH_METAKEY_BLUE_PRIMARY_X = 4--><!--Device-OH_METAKEY_BLUE_PRIMARY_X = 4-End--> |
| OH_METAKEY_BLUE_PRIMARY_Y = 5 | Indicates the Y coordinate of the blue base color.<br><!--Device-OH_METAKEY_BLUE_PRIMARY_Y = 5--><!--Device-OH_METAKEY_BLUE_PRIMARY_Y = 5-End--> |
| OH_METAKEY_WHITE_PRIMARY_X = 6 | Indicates the X coordinate of the white point.<br><!--Device-OH_METAKEY_WHITE_PRIMARY_X = 6--><!--Device-OH_METAKEY_WHITE_PRIMARY_X = 6-End--> |
| OH_METAKEY_WHITE_PRIMARY_Y = 7 | Indicates the Y coordinate of a white point.<br><!--Device-OH_METAKEY_WHITE_PRIMARY_Y = 7--><!--Device-OH_METAKEY_WHITE_PRIMARY_Y = 7-End--> |
| OH_METAKEY_MAX_LUMINANCE = 8 | Maximum brightness.<br><!--Device-OH_METAKEY_MAX_LUMINANCE = 8--><!--Device-OH_METAKEY_MAX_LUMINANCE = 8-End--> |
| OH_METAKEY_MIN_LUMINANCE = 9 | Minimal brightness.<br><!--Device-OH_METAKEY_MIN_LUMINANCE = 9--><!--Device-OH_METAKEY_MIN_LUMINANCE = 9-End--> |
| OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10 | Maximum content brightness level.<br><!--Device-OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10--><!--Device-OH_METAKEY_MAX_CONTENT_LIGHT_LEVEL = 10-End--> |
| OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11 | Maximum frame average luminance level.<br><!--Device-OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11--><!--Device-OH_METAKEY_MAX_FRAME_AVERAGE_LIGHT_LEVEL = 11-End--> |
| OH_METAKEY_HDR10_PLUS = 12 | HDR10 Plus。<br><!--Device-OH_METAKEY_HDR10_PLUS = 12--><!--Device-OH_METAKEY_HDR10_PLUS = 12-End--> |
| OH_METAKEY_HDR_VIVID = 13 | Vivid。<br><!--Device-OH_METAKEY_HDR_VIVID = 13--><!--Device-OH_METAKEY_HDR_VIVID = 13-End--> |

### OHSurfaceSource

```c
enum OHSurfaceSource
```

**Description**

Local window content source type enumeration.

<!--Device-enum OHSurfaceSource--><!--Device-enum OHSurfaceSource-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_SURFACE_SOURCE_DEFAULT = 0 | Default source of window content.<br><!--Device-OH_SURFACE_SOURCE_DEFAULT = 0--><!--Device-OH_SURFACE_SOURCE_DEFAULT = 0-End--> |
| OH_SURFACE_SOURCE_UI | The window content comes from the UI.<br><!--Device-OH_SURFACE_SOURCE_UI--><!--Device-OH_SURFACE_SOURCE_UI-End--> |
| OH_SURFACE_SOURCE_GAME | The window content comes from the game.<br><!--Device-OH_SURFACE_SOURCE_GAME--><!--Device-OH_SURFACE_SOURCE_GAME-End--> |
| OH_SURFACE_SOURCE_CAMERA | The window content comes from the camera.<br><!--Device-OH_SURFACE_SOURCE_CAMERA--><!--Device-OH_SURFACE_SOURCE_CAMERA-End--> |
| OH_SURFACE_SOURCE_VIDEO | The window content is from the video.<br><!--Device-OH_SURFACE_SOURCE_VIDEO--><!--Device-OH_SURFACE_SOURCE_VIDEO-End--> |


## Function description

### OH_NativeWindow_CreateNativeWindow()

```c
OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)
```

**Description**

Creates an OHNativeWindow instance. Each call produces a new OHNativeWindow instance. Note: This interface is unavailable and can be created using [OH_NativeImage_AcquireNativeWindow()](capi-native-image-h.md#oh_nativeimage_acquirenativewindow) or XComponent.<br> *

<!--Device-OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)--><!--Device-OHNativeWindow* OH_NativeWindow_CreateNativeWindow(void* pSurface)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Deprecated**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| void\* pSurface | [in] A pointer to ProducerSurface of the sptr<OHOS::Surface> type. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHNativeWindow\*](capi-oh-nativebuffer-nativewindow.md) | Returns a pointer to a structure instance of [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md). |

### OH_NativeWindow_DestroyNativeWindow()

```c
void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)
```

**Description**

The value of reference counting of the OHNativeWindow object is decreased by 1. When the reference count is 0, the OHNativeWindow object is destructed. This interface is a non-thread-safe interface.

<!--Device-void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)--><!--Device-void OH_NativeWindow_DestroyNativeWindow(OHNativeWindow* window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md)\* window | [in] Pointer to an OHNativeWindow structure instance. |

### OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer()

```c
OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)
```

**Description**

Creates an OHNativeWindowBuffer instance. Each call will generate a new OHNativeWindowBuffer instance. Note: This interface is unavailable and is replaced by [OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer()](capi-external-window-h.md#oh_nativewindow_createnativewindowbufferfromnativebuffer).<br> *

<!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)--><!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromSurfaceBuffer(void* pSurfaceBuffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Deprecated**: 12

**Replaced by**: OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer

**Parameters**:

| Parameter | Description |
| -- | -- |
| void\* pSurfaceBuffer | [in] Pointer to the producer buffer. The type is sptr<OHOS::SurfaceBuffer>. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHNativeWindowBuffer\*](capi-oh-nativebuffer-nativewindowbuffer.md) | Returns a pointer to a structure instance of [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md). |

### OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer()

```c
OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)
```

**Description**

Creates an OHNativeWindowBuffer instance. Each call will generate a new OHNativeWindowBuffer instance. This interface must be used together with the [OH_NativeWindow_DestroyNativeWindowBuffer()](capi-external-window-h.md#oh_nativewindow_destroynativewindowbuffer) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)--><!--Device-OHNativeWindowBuffer* OH_NativeWindow_CreateNativeWindowBufferFromNativeBuffer(OH_NativeBuffer* nativeBuffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md)\* nativeBuffer | [in] A pointer to [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [OHNativeWindowBuffer\*](capi-oh-nativebuffer-nativewindowbuffer.md) | Returns a pointer to a structure instance of [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md). |

### OH_NativeWindow_DestroyNativeWindowBuffer()

```c
void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)
```

**Description**

The value of reference counting of the OHNativeWindowBuffer object is decreased by 1. When the reference count is 0, the OHNativeWindowBuffer object is destructed. This interface is a non-thread-safe interface.

<!--Device-void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)--><!--Device-void OH_NativeWindow_DestroyNativeWindowBuffer(OHNativeWindowBuffer* buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\* buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |

### OH_NativeWindow_NativeWindowRequestBuffer()

```c
int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)
```

**Description**

Apply for an OHNativeWindowBuffer through the OHNativeWindow object for content production. Before calling this MPI, you need to set the width and height of OHNativeWindow by calling [SET_BUFFER_GEOMETRY](capi-external-window-h.md#nativewindowoperation). If the width and height are not set, the default width and height set on the consumer end are used. This interface must be used together with the [OH_NativeWindow_NativeWindowFlushBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowflushbuffer) interface. Otherwise, the memory will be used up. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)--><!--Device-int32_t OH_NativeWindow_NativeWindowRequestBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*\*buffer | [out] A pointer to the [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) pointer(secondary pointer). You can obtain the BufferHandle structure by calling OH_NativeWindow_GetBufferHandleFromNative() to access the buffer memory. |
| int \*fenceFd | [out] A file descriptor handle used for GPU/CPU synchronization. The values and meanings are as follows: Return ≥ 0: The buffer is being used by the GPU. Wait until the file descriptor fenceFd is ready. Return - 1: The buffer can be used directly. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When the window, buffer, or fenceFd is a null pointer or the window object is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When no buffer is available in the buffer queue, [NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer does not exist, [NATIVE_ERROR_NO_CONSUMER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If no listener is registered on the consumer, [NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer is connected, {@NATIVE_ERROR_CONSUMER_CONNECTED} is returned. </li> <li>When the client is disconnected from the consumer, {@NATIVE_ERROR_CONSUMER_DISCONNECTED} is returned. </li> <li>The surface of the window is a null pointer, or the buffer fails to be requested due to unknown reasons. Returns [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeWindow_NativeWindowFlushBuffer()

```c
int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)
```

**Description**

Use the OHNativeWindow to place the OHNativeWindowBuffer of the produced content back to the buffer queue for content consumption. The system closes fenceFd. You do not need to close fenceFd. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)--><!--Device-int32_t OH_NativeWindow_NativeWindowFlushBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer, int fenceFd, Region region)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |
| int fenceFd | [in] A file descriptor handle for synchronizing the timing. The values and meanings are as follows: Return - 1: The CPU rendering is complete and the timing synchronization is not required. If the return value is greater than or equal to 0, the object is synchronized from the GPU(for example, eglDupNativeFenceFDANDROID of the EGL). The peer end needs to synchronize the timing through this fenceFd. |
| [Region](capi-nativewindow-region.md) region | [in] A region structure, indicating a dirty region where content is updated. The maximum number of Region.rectNumber is 1000. When rectNumber is less than or equal to 0 or greater than 1000, the entire buffer is used as the dirty area. Region.rect uses the lower left corner of the buffer as the coordinate origin. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window or buffer is a null pointer, the window object is invalid, or the surface of the window is a null pointer, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li> When the buffer status is not REQUESTED or Attached, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is not in the buffer of the queue, [NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When the buffer or synchronization fence is invalid, [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If no listener is registered on the consumer, [NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer does not exist, [NATIVE_ERROR_NO_CONSUMER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the device is disconnected from the consumer, [NATIVE_ERROR_CONSUMER_DISCONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the underlying HDI interface fails to be invoked, [NATIVE_ERROR_HDI_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When sending the display buffer fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetLastFlushedBuffer()

```c
int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])
```

**Description**

Obtains the OHNativeWindowBuffer that is sent back to the buffer queue last time from the OHNativeWindow.

<!--Device-int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])--><!--Device-int32_t OH_NativeWindow_GetLastFlushedBuffer(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 11

**Deprecated**: 12

**Replaced by**: OH_NativeWindow_GetLastFlushedBufferV2

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*\*buffer | [out] Pointer to the OHNativeWindowBuffer structure. |
| int \*fenceFd | [out] A pointer to a file descriptor. |
| float matrix[16] | [out] indicates the retrieved 4 * 4 transformation matrix. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When the window, buffer, or fenceFd is a null pointer or the window object is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If there is no buffer for the last display, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When reading the buffer or transformation matrix fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowAbortBuffer()

```c
int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**Description**

The OHNativeWindow returns the previously applied OHNativeWindowBuffer to the buffer queue for next application. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowAbortBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window or buffer is a null pointer, the window object is invalid, or the surface of the window is a null pointer, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeWindow_NativeWindowHandleOpt()

```c
int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)
```

**Description**

Sets or obtains the attributes of the OHNativeWindow, including the width, height, and content format. This interface is a non-thread-safe interface. <p><strong>API Description</strong> <strong>Performance Description</strong> <p> By default, the window buffer in the current operating system is accessed through the CPU. If the application does not need to use the CPU to access the window buffer data, you can actively disable the CPU access to improve energy efficiency and reduce power consumption. </p><p>For details about how to optimize the power consumption of the read and write operations of the data buffer, see [How to Disable the CPU Access Window Buffer to Reduce Power Consumption](https://developer.huawei.com/consumer/cn/doc/doccenter-dev-faq/faqs-arkgraphics-2d-14). </p> </p>

<!--Device-int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)--><!--Device-int32_t OH_NativeWindow_NativeWindowHandleOpt(OHNativeWindow *window, int code, ...)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| int code | [in] indicates the operation code. For details, see [NativeWindowOperation](capi-external-window-h.md#nativewindowoperation). Otherwise, unexpected behavior may occur. |
| [](capi-external-window-h.md#).[](capi-external-window-h.md#).[](capi-external-window-h.md#).[](capi-external-window-h.md#) | [in] Variable parameter, which must be the same as the data type corresponding to the operation code. The number of input parameters must be transferred strictly according to the operation code prompt. Otherwise, undefined behavior may occur. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed or the operation code is not in the enumerated range, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, or the surface of the window is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetBufferHandleFromNative()

```c
BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)
```

**Description**

Obtain the BufferHandle pointer of the buffer through OHNativeWindowBuffer. This interface is a non-thread-safe interface.

<!--Device-BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)--><!--Device-BufferHandle *OH_NativeWindow_GetBufferHandleFromNative(OHNativeWindowBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [BufferHandle \*](capi-nativewindow-bufferhandle.md) | Returns a pointer to a structure instance of [BufferHandle](capi-nativewindow-bufferhandle.md). |

### OH_NativeWindow_NativeObjectReference()

```c
int32_t OH_NativeWindow_NativeObjectReference(void *obj)
```

**Description**

Add a NativeObject reference counting. This interface must be used together with the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeObjectReference(void *obj)--><!--Device-int32_t OH_NativeWindow_NativeObjectReference(void *obj)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*obj | [in] Pointer to an OHNativeWindow or OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When obj is a null pointer or is not a valid NativeObject, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeObjectUnreference()

```c
int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)
```

**Description**

Reduce the reference counting of a native object. When the reference count is reduced to 0, the native object is destructed. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)--><!--Device-int32_t OH_NativeWindow_NativeObjectUnreference(void *obj)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*obj | [in] Pointer to an OHNativeWindow or OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When obj is a null pointer or obj is not a valid NativeObject, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetNativeObjectMagic()

```c
int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)
```

**Description**

Obtains the MagicId of the NativeObject. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)--><!--Device-int32_t OH_NativeWindow_GetNativeObjectMagic(void *obj)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*obj | [in] Pointer to an OHNativeWindow or OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | The return value of MagicId is a magic number, which is unique for each NativeObject. |

### OH_NativeWindow_NativeWindowSetScalingMode()

```c
int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)
```

**Description**

Sets the ScalingMode of the OHNativeWindow.

<!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingMode(OHNativeWindow *window, uint32_t sequence, OHScalingMode scalingMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Replaced by**: OH_NativeWindow_NativeWindowSetScalingModeV2

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| uint32_t sequence | [in] Sequence of the production buffer. |
| [OHScalingMode](capi-external-window-h.md#ohscalingmode) scalingMode | [in] Enumerated value OHScalingMode. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the scalingMode exceeds the valid range, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When setting the zoom mode fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowSetMetaData()

```c
int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)
```

**Description**

Sets the OHNativeWindow metadata.

<!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaData(OHNativeWindow *window, uint32_t sequence, int32_t size, const OHHDRMetaData *metaData)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Replaced by**: OH_NativeBuffer_SetMetadataValue

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| uint32_t sequence | [in] Sequence of the production buffer. |
| int32_t size | [in] Size of the OHHDRMetaData array. The maximum value is 3000. If the value exceeds 3000, the value NATIVE_ERROR_INVALID_ARGUMENT is returned. |
| [const OHHDRMetaData](capi-nativewindow-ohhdrmetadata.md) \*metaData | [in] Pointer to the OHHDRMetaData array. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, the size is less than or equal to 0 or greater than 3000, or the metaData is null, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When metadata fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowSetMetaDataSet()

```c
int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)
```

**Description**

Sets the metadata set of the OHNativeWindow.

<!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetMetaDataSet(OHNativeWindow *window, uint32_t sequence, OHHDRMetadataKey key, int32_t size, const uint8_t *metaData)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Replaced by**: OH_NativeBuffer_SetMetadataValue

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| uint32_t sequence | [in] Sequence of the production buffer. |
| [OHHDRMetadataKey](capi-external-window-h.md#ohhdrmetadatakey) key | [in] Enumerated value OHHDRMetadataKey. |
| int32_t size | [in] uint8_t vector size. The maximum value is 3000. If the value exceeds 3000, NATIVE_ERROR_INVALID_ARGUMENT is returned. |
| metaDate | [in] Pointer to the uint8_t vector. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>The window pointer is null, the window object is invalid, the surface of the window is null, the key is out of the valid range, and the size is less than or equal to 0. or greater than 3000, if metaData is a null pointer, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the metadata set fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowSetTunnelHandle()

```c
int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)
```

**Description**

Set TunnelHandle for OHNativeWindow. Note: API version 10 and later versions are discarded and no substitute API is provided.<br> *

<!--Device-int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetTunnelHandle(OHNativeWindow *window, const OHExtDataHandle *handle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 9

**Deprecated**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [const OHExtDataHandle](capi-nativewindow-ohextdatahandle.md) \*handle | [in] Pointer to OHExtDataHandle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the handle is null, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When setting TunnelHandle fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowAttachBuffer()

```c
int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**Description**

Add the OHNativeWindowBuffer to the OHNativeWindow. The number of buffers is limited by the configured buffer queue size. This interface must be used together with the [OH_NativeWindow_NativeWindowDetachBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowdetachbuffer) interface. Otherwise, memory management may be disordered. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowAttachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window or buffer is a null pointer, the window object is invalid, or the surface of the window is a null pointer, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the buffer is already in the buffer, [NATIVE_ERROR_BUFFER_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer fails to be attached, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer queue is full, [NATIVE_ERROR_BUFFER_QUEUE_FULL](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer handle is empty(local path mapping fails), or the buffer handle field transferred across processes is tampered with, Returns [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the buffer handle is not initialized, [NATIVE_ERROR_NOT_INIT](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li> When the buffer fails to map the underlying memory, [NATIVE_ERROR_HDI_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the underlying interface fails to be invoked, [NATIVE_ERROR_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeWindow_NativeWindowDetachBuffer()

```c
int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)
```

**Description**

Detach the OHNativeWindowBuffer from the OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)--><!--Device-int32_t OH_NativeWindow_NativeWindowDetachBuffer(OHNativeWindow *window, OHNativeWindowBuffer *buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*buffer | [in] Pointer to an OHNativeWindowBuffer structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window or buffer is a null pointer, the window object is invalid, or the surface of the window is a null pointer, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the buffer status is abnormal, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is not in the buffer, [NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer fails to be detached, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer handle is not initialized, [NATIVE_ERROR_NOT_INIT](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the underlying interface fails to be invoked, [NATIVE_ERROR_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeWindow_GetSurfaceId()

```c
int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)
```

**Description**

Obtain the corresponding surfaceId through OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)--><!--Device-int32_t OH_NativeWindow_GetSurfaceId(OHNativeWindow *window, uint64_t *surfaceId)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| uint64_t \*surfaceId | [out] Pointer to the ID of a surface. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the surfaceId of the window is null, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeWindow_CreateNativeWindowFromSurfaceId()

```c
int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)
```

**Description**

Create an OHNativeWindow based on surfaceId. This interface must be used together with the [OH_NativeWindow_DestroyNativeWindow()](capi-external-window-h.md#oh_nativewindow_destroynativewindow) interface. Otherwise, memory leakage occurs. If the OHNativeWindow is released concurrently, you need to use [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference) and OH_NativeWindow_NativeObjectUnreference() to increase and decrease reference counting by 1 for the OHNativeWindow. The surface obtained by using surfaceId must be created in the current process and cannot be obtained across processes. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)--><!--Device-int32_t OH_NativeWindow_CreateNativeWindowFromSurfaceId(uint64_t surfaceId, OHNativeWindow **window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint64_t surfaceId | [in] ID of a surface. |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*\*window | [out] Level-2 pointer of an OHNativeWindow structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null or the surface corresponding to surfaceId does not exist, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_NativeWindowSetScalingModeV2()

```c
int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)
```

**Description**

Sets the rendering scaling mode of the OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)--><!--Device-int32_t OH_NativeWindow_NativeWindowSetScalingModeV2(OHNativeWindow *window, OHScalingModeV2 scalingMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHScalingModeV2](capi-external-window-h.md#ohscalingmodev2) scalingMode | [in] An enumerated value of the OHScalingModeV2 type. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the scalingMode exceeds the valid range, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_SetBufferHold()

```c
void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)
```

**Description**

The single-frame buffer mechanism is enabled. A frame is buffered in advance and the display is delayed to smooth the frame rate fluctuation. After this function is enabled, the system reserves a frame buffer as the buffer. The frame is displayed on the screen after a display period. When extra-long frames or uneven frames occur in subsequent rendering, the buffered frames can be used to fill in blanks to reduce frame freezing. It is recommended that this function be invoked before a rendering peak is expected to occur to establish buffer protection. The cache takes effect only once and automatically expires after being consumed. To continuously protect the cache, you need to invoke this interface again. Applies to scenarios that require high frame rate stability, such as games, animations, and complex UI rendering. However, one-frame display delay is introduced.(For example, when the refresh rate is 60hz, the display is delayed by 16.6ms.). It is not recommended that this function be used in high-interaction real-time scenarios. This interface is a non-thread-safe interface.

<!--Device-void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)--><!--Device-void OH_NativeWindow_SetBufferHold(OHNativeWindow *window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |

### OH_NativeWindow_WriteToParcel()

```c
int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)
```

**Description**

Writes the window object to the IPC serialized object. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)--><!--Device-int32_t OH_NativeWindow_WriteToParcel(OHNativeWindow *window, OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md) \*parcel | [out] A pointer to the structure instance of [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the parcel is null or invalid, the surface of the window is null, and the producer is null, or if writing the serialized object fails, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_ReadFromParcel()

```c
int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)
```

**Description**

Reads the window object from the IPC serialized object. This interface creates an OHNativeWindow. When the window object is used up, developers need to use this interface together with the [OH_NativeWindow_DestroyNativeWindow()](capi-external-window-h.md#oh_nativewindow_destroynativewindow) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)--><!--Device-int32_t OH_NativeWindow_ReadFromParcel(OHIPCParcel *parcel, OHNativeWindow **window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md) \*parcel | [in] A pointer to the [OHIPCParcel](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcparcel.md) structure instance. |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*\*window | [out] A second-level pointer to the structure instance of [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When parcel is null, invalid, or window is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the remote object fails to be read or the surface fails to be created, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetLastFlushedBufferV2()

```c
int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])
```

**Description**

Obtains the last OHNativeWindow buffer sent back to the buffer queue from the OHNativeWindow. The difference between this interface and OH_NativeWindow_GetLastFlushedBuffer() is that the matrix is different. This interface must be used together with the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])--><!--Device-int32_t OH_NativeWindow_GetLastFlushedBufferV2(OHNativeWindow *window, OHNativeWindowBuffer **buffer, int *fenceFd, float matrix[16])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] Pointer to an OHNativeWindow structure instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md) \*\*buffer | [out] Pointer to the OHNativeWindowBuffer structure. |
| int \*fenceFd | [out] A pointer to a file descriptor. |
| float matrix[16] | [out] indicates the retrieved 4 * 4 transformation matrix. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window, buffer, or fenceFd is null or the window object is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If there is no buffer for the last display, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When reading the buffer or transformation matrix fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If this interface is invoked again before the buffer obtained by using this interface is flushed, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer status sent last time is abnormal, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_SetColorSpace()

```c
int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)
```

**Description**

Sets color space properties for OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)--><!--Device-int32_t OH_NativeWindow_SetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace colorSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace) colorSpace | [in] color space set for OHNativeWindow. The value is obtained from [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null, the window object is invalid, or the colorSpace is not supported, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When setting the color space fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetColorSpace()

```c
int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)
```

**Description**

Obtains the OHNativeWindow color space attribute. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)--><!--Device-int32_t OH_NativeWindow_GetColorSpace(OHNativeWindow *window, OH_NativeBuffer_ColorSpace *colorSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace) \*colorSpace | [out] color space set for OHNativeWindow. The value is obtained from [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, or the colorSpace is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the color space is not set or cannot be identified, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_SetMetadataValue()

```c
int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**Description**

Sets the metadata property value for OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeWindow_SetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey) metadataKey | [in] OHNativeWindow metadata type. The value is obtained from [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| int32_t size | [in] uint8_t vector size. For the value range, see [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| uint8_t \*metadata | [in] Pointer to the uint8_t vector. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null, the window object is invalid, the surface of the window is null, the metadata is null, or the size is less than or equal to 0 or greater than 3000, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>If metadataKey is not supported, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When metadata fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_GetMetadataValue()

```c
int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**Description**

Obtains the value of the OHNativeWindow metadata attribute. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeWindow_GetMetadataValue(OHNativeWindow *window, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey) metadataKey | [in] Window metadata type. The value is obtained from [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| int32_t \*size | [out] size of the uint8_t vector. For the value range, see [OH_NativeBuffer_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_metadatakey). |
| uint8_t \*\*metadata | [out] Level-2 pointer to the uint8_t vector. After the interface is successfully called, the caller must release the pointer by using delete[]. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the metadata or size is null, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>If metadataKey is not supported, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the metadata type is not supported, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the metadata is empty or the memory copy fails, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_CleanCache()

```c
int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)
```

**Description**

Clears the OHNativeWindowBuffer cache in the OHNativeWindow. Before using this API to clear the cache, ensure that the OHNativeWindowBuffer has been successfully applied for by calling the [OH_NativeWindow_NativeWindowRequestBuffer()](capi-external-window-h.md#oh_nativewindow_nativewindowrequestbuffer) API. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)--><!--Device-int32_t OH_NativeWindow_CleanCache(OHNativeWindow *window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, or the surface of the window is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the consumer is connected, [NATIVE_ERROR_CONSUMER_CONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer does not exist, [NATIVE_ERROR_CONSUMER_DISCONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_PreAllocBuffers()

```c
int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)
```

**Description**

Apply for multiple OHNativeWindowBuffer blocks in advance through the OHNativeWindow object for content production. Before calling this MPI, you need to set the width and height of OHNativeWindow by calling [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt). This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)--><!--Device-int32_t OH_NativeWindow_PreAllocBuffers(OHNativeWindow *window, uint32_t allocBufferCnt)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| uint32_t allocBufferCnt | [in] Number of buffers applied in advance. When the value of allocBufferCnt is greater than the value of bufferQueueSize, only buffers with the value of bufferQueueSize can be applied for in advance. The value of bufferQueueSize can be obtained through [OH_NativeWindow_NativeWindowHandleOpt()](capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null, the window object is invalid, the surface of the window is null, or allocBufferCnt is 0, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer queue is full, [NATIVE_ERROR_BUFFER_QUEUE_FULL](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_LockBuffer()

```c
int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)
```

**Description**

Apply for an OHNativeWindowBuffer through the OHNativeWindow object for content production and lock the OHNativeWindowBuffer. This interface must be used together with the [OH_NativeWindow_UnlockAndFlushBuffer()](capi-external-window-h.md#oh_nativewindow_unlockandflushbuffer) interface. After this interface is invoked to lock the OHNativeWindowBuffer, you need to invoke the OH_NativeWindow_UnlockAndFlushBuffer() interface to unlock the OHNativeWindowBuffer. If this API is invoked to lock the OHNativeWindowBuffer repeatedly, an error code indicating that the operation is invalid is returned. This API supports direct rendering of images by reading and writing the memory on the CPU. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)--><!--Device-int32_t OH_NativeWindow_LockBuffer(OHNativeWindow* window, Region region, OHNativeWindowBuffer** buffer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md)\* window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [Region](capi-nativewindow-region.md) region | [in] A region structure, indicating a dirty region where content is updated. The maximum number of Region.rectNumber is 1000. When rectNumber is less than or equal to 0 or greater than 1000, the entire buffer is used as the dirty area. Region.rect uses the lower left corner of the buffer as the coordinate origin. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\*\* buffer | [out] A secondary pointer to [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window or buffer is a null pointer, or the window object is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the surface of the window is null or the buffer fails to be locked, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When no buffer is available in the buffer queue, [NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer does not exist, [NATIVE_ERROR_NO_CONSUMER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the device is disconnected from the consumer, [NATIVE_ERROR_CONSUMER_DISCONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the consumer is connected, [NATIVE_ERROR_CONSUMER_CONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If no listener is registered on the consumer, [NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer handle is abnormal, [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the bottom-layer HDI interface fails to be invoked, [NATIVE_ERROR_HDI_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_UnlockAndFlushBuffer()

```c
int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)
```

**Description**

Use the OHNativeWindow to place the OHNativeWindowBuffer of the generated content back to the buffer queue for content consumption and unlock the OHNativeWindowBuffer. This interface must be used together with the [OH_NativeWindow_LockBuffer()](capi-external-window-h.md#oh_nativewindow_lockbuffer) interface. If this API is invoked to unlock the OHNativeWindowBuffer repeatedly, an error code indicating that the operation is invalid is returned. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)--><!--Device-int32_t OH_NativeWindow_UnlockAndFlushBuffer(OHNativeWindow* window)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md)\* window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null or the window object is invalid, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If the consumer does not exist, [NATIVE_ERROR_NO_CONSUMER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer status does not allow flushing, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is not in the buffer queue buffer, [NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If no listener is registered on the consumer, [NATIVE_ERROR_CONSUMER_NO_LISTENER_REGISTERED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When cross-process communication fails, [NATIVE_ERROR_BINDER_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the surface of the window is null or fails due to unknown reasons, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer handle is abnormal, [NATIVE_ERROR_INVALID_OPERATION](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the consumer is not connected, [NATIVE_ERROR_CONSUMER_DISCONNECTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the bottom-layer HDI interface fails to be invoked, [NATIVE_ERROR_HDI_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_Set3DMetadataValue()

```c
int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**Description**

Sets the 3D metadata attribute value for OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeWindow_Set3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_3D_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_3d_metadatakey) metadataKey | [in] 3D metadata type of OHNativeWindow. |
| int32_t size | [in] uint8_t vector size. |
| uint8_t \*metadata | [in] Pointer to the uint8_t vector. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window pointer is null, the window object is invalid, the surface of the window is null, the metadata is null, or the size is less than or equal to 0 or greater than 3000, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When size does not match VideoDimType, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>If metadataKey is not supported, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the memory copy fails or the 3D metadata fails to be set, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeWindow_Get3DMetadataValue()

```c
int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**Description**

Obtains the 3D metadata attribute value of OHNativeWindow. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeWindow_Get3DMetadataValue(OHNativeWindow *window, OH_NativeBuffer_3D_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeWindow

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) \*window | [in] A pointer to the [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) structure instance. |
| [OH_NativeBuffer_3D_MetadataKey](capi-buffer-common-h.md#oh_nativebuffer_3d_metadatakey) metadataKey | [in] 3D metadata type of OHNativeWindow. |
| int32_t \*size | [out] size of the uint8_t vector. |
| uint8_t \*\*metadata | [out] Level-2 pointer to the uint8_t vector, which is used as an output parameter. After the interface is successfully called, the caller must call delete[] to release the pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the window is null, the window object is invalid, the surface of the window is null, or the metadata or size is null, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>If metadataKey is not supported, [NATIVE_ERROR_UNSUPPORTED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the memory copy fails or the 3D metadata fails to be obtained, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |


