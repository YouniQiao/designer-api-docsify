# native_image.h

## Overview

Define functions for obtaining and using NativeImage. The NativeImage module provides the bridge capability between Surface and OpenGL ES textures and supports the buffer transfer mechanism between the production end and the consumer end. Developers can use OH_NativeImage to bind surface content to OpenGL ES textures for rendering, or obtain buffers as consumers for processing. For details, see NativeImage Development Guide(C/C++)](docroot://graphics/native-image-guidelines.md).

**Library**: libnative_image.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Related module**: [OH_NativeImage](capi-arkgraphics2d-oh-nativeimage.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) | OH_OnFrameAvailableListener | An OH_NativeImage listener. The listening structure is registered through the [OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener) interface. When a buffer can be obtained, the callback is triggered to the user. |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) | - | Provides the OH_NativeImage structure declaration. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_OnFrameAvailable)(void \*context)](#oh_onframeavailable) | OH_OnFrameAvailable | Callback function triggered when a buffer is available. |
| [OH_NativeImage\* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)](#oh_nativeimage_create) | - | Creates an OH_NativeImage instance associated with the OpenGL ES's texture ID and texture target. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [OHNativeWindow\* OH_NativeImage_AcquireNativeWindow(OH_NativeImage\* image)](#oh_nativeimage_acquirenativewindow) | - | Gets the OHNativeWindow pointer associated with OH_NativeImage. This interface is a non-thread-safe interface. The OHNativeWindow obtained by this interface does not need to be released. Running [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) will decrease the value of OHNativeWindow reference counting by 1. When [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) is executed, set the OHNativeWindow pointer obtained by calling this API to null to prevent wild pointers from being generated. |
| [int32_t OH_NativeImage_AttachContext(OH_NativeImage\* image, uint32_t textureId)](#oh_nativeimage_attachcontext) | - | The OH_NativeImage instance is attached to the current OpenGL ES context, and the OpenGL ES texture is bound to GL_TEXTURE_EXTERNAL_OES and updated with OH_NativeImage. When you need to switch textures or free resources, call [OH_NativeImage_DetachContext()](capi-native-image-h.md#oh_nativeimage_detachcontext) to unbind. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_DetachContext(OH_NativeImage\* image)](#oh_nativeimage_detachcontext) | - | Detach the OH_NativeImage instance from the current OpenGL ES context. This API is used together with [OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext). This API can be called only after [OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext) is called. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage\* image)](#oh_nativeimage_updatesurfaceimage) | - | Obtains the OpenGL ES texture associated with the latest frame update through OH_NativeImage. This API needs to be invoked in the thread of the OpenGL ES environment context. This API is invoked after the [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) callback is received. This interface is a non-thread-safe interface. |
| [int64_t OH_NativeImage_GetTimestamp(OH_NativeImage\* image)](#oh_nativeimage_gettimestamp) | - | Gets the relevant timestamp of the texture image for which OH_NativeImage_UpdateSurfaceImage() was most recently called. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_gettransformmatrix) | - | Gets the transformation matrix of the texture image that recently called OH_NativeImage_UpdateSurfaceImage(). This interface is a non-thread-safe interface.(Deprecated) |
| [int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage\* image, uint64_t\* surfaceId)](#oh_nativeimage_getsurfaceid) | - | Obtains the surface ID of OH_NativeImage. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage\* image, OH_OnFrameAvailableListener listener)](#oh_nativeimage_setonframeavailablelistener) | - | Sets the available callback for frames. Other interfaces of the module cannot be invoked in the callback function. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage\* image)](#oh_nativeimage_unsetonframeavailablelistener) | - | Cancels the frame available callback. This interface is a non-thread-safe interface. |
| [void OH_NativeImage_Destroy(OH_NativeImage\*\* image)](#oh_nativeimage_destroy) | - | Destroys the OH_NativeImage instance created by using OH_NativeImage_Create(). After the destruction, the OH_NativeImage pointer is assigned a null value. In addition, the corresponding OHNativeWindow reference counting is decreased by 1. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_gettransformmatrixv2) | - | Obtain the transformation matrix of the texture image recently called OH_NativeImage_UpdateSurfaceImage() according to the rotation angle set at the production end. The matrix is updated only after the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface is invoked. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_getbuffermatrix) | - | Obtains the transform matrix that combines with crop rect.<br> This API returns a transform matrix that combines the crop rect. Note that the matrix will not be updated until <b>OH_NativeImage_UpdateSurfaceImage</b> is called. This interface is a non-thread-safe type interface. |
| [int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\*\* nativeWindowBuffer, int\* fenceFd)](#oh_nativeimage_acquirenativewindowbuffer) | - | Obtain an OHNativeWindowBuffer from OH_NativeImage on the consumer end. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This API creates an OHNativeWindowBuffer. When the OHNativeWindowBuffer is used, you need to increase the value of reference counting by one through the [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference) interface. When the OHNativeWindowBuffer is used up, you need to decrease its reference count by one by calling the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. This interface must be used together with the [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer) interface. Otherwise, memory leakage occurs. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\* nativeWindowBuffer, int fenceFd)](#oh_nativeimage_releasenativewindowbuffer) | - | Return the OHNativeWindowBuffer to the buffer queue through the OH_NativeImage instance. The system closes fenceFd. You do not need to close fenceFd. When the interface returns a failure, you need to run the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) command to decrease the value of buffer reference counting by one. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [OH_NativeImage\* OH_ConsumerSurface_Create(void)](#oh_consumersurface_create) | - | Create an OH_NativeImage instance as the surface consumer. This API is used only for memory rotation at the surface consumer end. The created OH_NativeImage does not actively perform memory rendering processing. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface works with [OH_NativeImage_AcquireNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_acquirenativewindowbuffer) and [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer). This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface. |
| [int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage\* image, uint64_t usage)](#oh_consumersurface_setdefaultusage) | - | Set the default read/write mode. This interface is a non-thread-safe interface. |
| [int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage\* image, int32_t width, int32_t height)](#oh_consumersurface_setdefaultsize) | - | Sets the default dimensions of the geometry. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage\* image, bool isOpen)](#oh_nativeimage_setdropbuffermode) | - | Indicates whether OH_NativeImage is the frame loss mode for rendering. In this mode, most buffers generated at the production end are discarded, and the latest buffers are displayed on the screen in time. This mode cannot meet the requirement of high frame rate. You are advised to invoke this interface immediately after the [OH_NativeImage_Create()](capi-native-image-h.md#oh_nativeimage_create) interface is invoked. This interface takes effect only when it is used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface is a non-thread-safe interface. The number of listener callbacks set by [OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener) does not decrease because the frame loss mode is set. |
| [OH_NativeImage\* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)](#oh_nativeimage_createwithsinglebuffermode) | - | Creates an OH_NativeImage instance using the texture ID, which is associated with the texture ID and texture target of OpenGL ES, and selects whether to set single buffer mode. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. In single-buffer mode, the [OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage) interface needs to be called to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface. |
| [OH_NativeImage\* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)](#oh_consumersurface_createwithsinglebuffermode) | - | Create an [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance without using the texture ID as the surface consumer and select whether to set the single-buffer mode. This API is used only for memory rotation at the surface consumer end. The created [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) does not actively perform memory rendering processing. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. In single-buffer mode, the [OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage) interface needs to be called to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage\* image)](#oh_nativeimage_releasetextimage) | - | Unbinds the SurfaceBuffer from the texture and restores the texture to the unused state. In single-buffer mode, you need to call this API to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_GetColorSpace(OH_NativeImage\* image, OH_NativeBuffer_ColorSpace\* colorSpace)](#oh_nativeimage_getcolorspace) | - | Gets the relevant color space of the texture image that recently called [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage). This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\*\* nativeWindowBuffer, int\* fenceFd)](#oh_nativeimage_acquirelatestnativewindowbuffer) | - | Obtain the latest OHNativeWindowBuffer produced by a producer through OH_NativeImage on the consumer end and discard the remaining buffers. The consumer can receive the callback of all available buffers(including discarded buffers) through the callback registered by [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md). This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This API creates an OHNativeWindowBuffer. When the OHNativeWindowBuffer is used, you need to increase the value of reference counting by one by calling [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference). When the OHNativeWindowBuffer is used up, you need to decrease the reference count by one through the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. This interface must be used together with the [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer) interface. Otherwise, memory leakage occurs. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_IsReleased(OH_NativeImage\* image, bool\* isReleased)](#oh_nativeimage_isreleased) | - | Queries whether the texture associated with [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) has been released. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_Release(OH_NativeImage\* image)](#oh_nativeimage_release) | - | Clears the OHNativeWindowBuffer cache for all [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) and detaches [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) from the OpenGL ES context. This interface is a non-thread-safe interface. |
| [int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage\* image, OH_NativeBuffer_ScreenInfoRect \*currentFrameRect, OH_NativeBuffer_ScreenInfoRect \*originalRect, float \*angle)](#oh_nativeimage_getscreeninfo) | - | This interface is used to obtain the screen information of the latest frame consumed by [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md). This interface is a non-thread-safe interface. |

## Function description

### OH_OnFrameAvailable()

```c
typedef void (*OH_OnFrameAvailable)(void *context)
```

**Description**

Callback function triggered when a buffer is available.

<!--Device-typedef void (*OH_OnFrameAvailable)(void *context)--><!--Device-typedef void (*OH_OnFrameAvailable)(void *context)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*context | [in] User-defined context information, which is returned to the user when the callback is triggered. |

### OH_NativeImage_Create()

```c
OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)
```

**Description**

Creates an OH_NativeImage instance associated with the OpenGL ES's texture ID and texture target. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)--><!--Device-OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t textureId | [in] OpenGL ES texture ID, which is associated with the OH_NativeImage instance. |
| uint32_t textureTarget | [in] OpenGL ES texture target. The value can be GL_TEXTURE_2D or GL_TEXTURE_EXTERNAL_OES. For details, see(https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-arkgraphics-2d-12). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | If the creation is successful, a pointer to the OH_NativeImage instance is returned. Otherwise, NULL is returned. |

### OH_NativeImage_AcquireNativeWindow()

```c
OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)
```

**Description**

Gets the OHNativeWindow pointer associated with OH_NativeImage. This interface is a non-thread-safe interface. The OHNativeWindow obtained by this interface does not need to be released. Running [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) will decrease the value of OHNativeWindow reference counting by 1. When [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) is executed, set the OHNativeWindow pointer obtained by calling this API to null to prevent wild pointers from being generated.

<!--Device-OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)--><!--Device-OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHNativeWindow\*](capi-oh-nativebuffer-nativewindow.md) | A pointer to the OHNativeWindow instance is returned on success, otherwise NULL is returned. |

### OH_NativeImage_AttachContext()

```c
int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)
```

**Description**

The OH_NativeImage instance is attached to the current OpenGL ES context, and the OpenGL ES texture is bound to GL_TEXTURE_EXTERNAL_OES and updated with OH_NativeImage. When you need to switch textures or free resources, call [OH_NativeImage_DetachContext()](capi-native-image-h.md#oh_nativeimage_detachcontext) to unbind. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)--><!--Device-int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| uint32_t textureId | [in] is the id of the OpenGL ES texture to which OH_NativeImage is attached. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL environment is abnormal, [NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL interface fails to be invoked, [NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_DetachContext()

```c
int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)
```

**Description**

Detach the OH_NativeImage instance from the current OpenGL ES context. This API is used together with [OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext). This API can be called only after [OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext) is called. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL environment is abnormal, [NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL interface fails to be invoked, [NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_UpdateSurfaceImage()

```c
int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)
```

**Description**

Obtains the OpenGL ES texture associated with the latest frame update through OH_NativeImage. This API needs to be invoked in the thread of the OpenGL ES environment context. This API is invoked after the [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) callback is received. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL environment is abnormal, [NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When no buffer is available, [NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer fails to be obtained, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL interface fails to be invoked, [NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_GetTimestamp()

```c
int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)
```

**Description**

Gets the relevant timestamp of the texture image for which OH_NativeImage_UpdateSurfaceImage() was most recently called. This interface is a non-thread-safe interface.

<!--Device-int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)--><!--Device-int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int64_t | Returns the associated timestamp of the texture image. |

### OH_NativeImage_GetTransformMatrix()

```c
int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])
```

**Description**

Gets the transformation matrix of the texture image that recently called OH_NativeImage_UpdateSurfaceImage(). This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Deprecated**: 12

**Replaced by**: OH_NativeImage_GetTransformMatrixV2

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| float matrix[16] | [out] is used to store the 4 x 4 change matrix to be obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, or the matrix is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the transformation matrix fails to be copied, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_GetSurfaceId()

```c
int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)
```

**Description**

Obtains the surface ID of OH_NativeImage. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)--><!--Device-int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| uint64_t\* surfaceId | [out] is the pointer to the surface number. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, or the surfaceId is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When a surface fails to be created, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_SetOnFrameAvailableListener()

```c
int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)
```

**Description**

Sets the available callback for frames. Other interfaces of the module cannot be invoked in the callback function. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)--><!--Device-int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) listener | [in] indicates the callback listener. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, or the listener is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_UnsetOnFrameAvailableListener()

```c
int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)
```

**Description**

Cancels the frame available callback. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_Destroy()

```c
void OH_NativeImage_Destroy(OH_NativeImage** image)
```

**Description**

Destroys the OH_NativeImage instance created by using OH_NativeImage_Create(). After the destruction, the OH_NativeImage pointer is assigned a null value. In addition, the corresponding OHNativeWindow reference counting is decreased by 1. This interface is a non-thread-safe interface.

<!--Device-void OH_NativeImage_Destroy(OH_NativeImage** image)--><!--Device-void OH_NativeImage_Destroy(OH_NativeImage** image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\*\* image | [in] Pointer to the OH_NativeImage instance. |

### OH_NativeImage_GetTransformMatrixV2()

```c
int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])
```

**Description**

Obtain the transformation matrix of the texture image recently called OH_NativeImage_UpdateSurfaceImage() according to the rotation angle set at the production end. The matrix is updated only after the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface is invoked. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| float matrix[16] | [out] is used to store the 4 x 4 transformation matrix to be obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, or the matrix is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the transformation matrix fails to be copied, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_GetBufferMatrix()

```c
int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])
```

**Description**

Obtains the transform matrix that combines with crop rect.<br> This API returns a transform matrix that combines the crop rect. Note that the matrix will not be updated until <b>OH_NativeImage_UpdateSurfaceImage</b> is called. This interface is a non-thread-safe type interface.

<!--Device-int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | Indicates the pointer to a <b>OH_NativeImage</b> instance. |
| float matrix[16] | Indicates the retrieved 4*4 transform matrix . |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) 0 - Success. [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) 40001000 - image is NULL. [NATIVE_ERROR_MEM_OPERATION_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) 30001000 - Memory operation error, failed to get transform matrix. |

### OH_NativeImage_AcquireNativeWindowBuffer()

```c
int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)
```

**Description**

Obtain an OHNativeWindowBuffer from OH_NativeImage on the consumer end. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This API creates an OHNativeWindowBuffer. When the OHNativeWindowBuffer is used, you need to increase the value of reference counting by one through the [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference) interface. When the OHNativeWindowBuffer is used up, you need to decrease its reference count by one by calling the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. This interface must be used together with the [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer) interface. Otherwise, memory leakage occurs. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)--><!--Device-int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\*\* nativeWindowBuffer | [out] Pointer to the OHNativeWindowBuffer pointer. |
| int\* fenceFd | [out] Pointer to the file descriptor handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is a null pointer, the image consumer is a null pointer, the nativeWindowBuffer is a null pointer, or the fenceFd is a null pointer, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When no buffer is available, [NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer fails to be obtained, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_ReleaseNativeWindowBuffer()

```c
int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)
```

**Description**

Return the OHNativeWindowBuffer to the buffer queue through the OH_NativeImage instance. The system closes fenceFd. You do not need to close fenceFd. When the interface returns a failure, you need to run the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) command to decrease the value of buffer reference counting by one. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)--><!--Device-int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\* nativeWindowBuffer | [in] Pointer to the OHNativeWindowBuffer instance. |
| int fenceFd | [in] File descriptor handle, which is used for concurrent synchronization control. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is a null pointer, the image consumer is a null pointer, or the nativeWindowBuffer is a null pointer, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the buffer is not in the buffer, [NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer status does not meet the expectation, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the underlying BufferQueue is empty, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_ConsumerSurface_Create()

```c
OH_NativeImage* OH_ConsumerSurface_Create(void)
```

**Description**

Create an OH_NativeImage instance as the surface consumer. This API is used only for memory rotation at the surface consumer end. The created OH_NativeImage does not actively perform memory rendering processing. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface works with [OH_NativeImage_AcquireNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_acquirenativewindowbuffer) and [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer). This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. This interface is a non-thread-safe interface.

<!--Device-OH_NativeImage* OH_ConsumerSurface_Create(void)--><!--Device-OH_NativeImage* OH_ConsumerSurface_Create(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | A pointer to the OH_NativeImage instance is returned on success, otherwise NULL is returned. |

### OH_ConsumerSurface_SetDefaultUsage()

```c
int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)
```

**Description**

Set the default read/write mode. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)--><!--Device-int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| uint64_t usage | [in] indicates the read/write mode. For details about the enumerated values, see [OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_ConsumerSurface_SetDefaultSize()

```c
int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)
```

**Description**

Sets the default dimensions of the geometry. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)--><!--Device-int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| int32_t width | [in] indicates the width of the geometric figure. The value range is greater than 0. The unit is pixel. |
| int32_t height | [in] indicates the height of the geometric figure. The value is greater than 0 and the unit is pixel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, the width is less than or equal to 0, or the height is less than or equal to 0, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeImage_SetDropBufferMode()

```c
int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)
```

**Description**

Indicates whether OH_NativeImage is the frame loss mode for rendering. In this mode, most buffers generated at the production end are discarded, and the latest buffers are displayed on the screen in time. This mode cannot meet the requirement of high frame rate. You are advised to invoke this interface immediately after the [OH_NativeImage_Create()](capi-native-image-h.md#oh_nativeimage_create) interface is invoked. This interface takes effect only when it is used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface is a non-thread-safe interface. The number of listener callbacks set by [OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener) does not decrease because the frame loss mode is set.

<!--Device-int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)--><!--Device-int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 17

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| bool isOpen | [in] Indicates whether to set frame loss for rendering. The value true indicates that the frame loss mode is set, and the value false indicates that the frame loss mode is not set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_CreateWithSingleBufferMode()

```c
OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)
```

**Description**

Creates an OH_NativeImage instance using the texture ID, which is associated with the texture ID and texture target of OpenGL ES, and selects whether to set single buffer mode. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. In single-buffer mode, the [OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage) interface needs to be called to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface.

<!--Device-OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)--><!--Device-OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t textureId | [in] OpenGL ES texture ID, which is associated with the OH_NativeImage instance. |
| uint32_t textureTarget | [in] OpenGL ES texture target. For details, see Select Texture Type. |
| bool singleBufferMode | [in] Whether to set the single-buffer mode. The value true indicates that the single-buffer mode is used, and the value false indicates that the single-buffer mode is not used. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | If the creation is successful, a pointer to the OH_NativeImage instance is returned. Otherwise, NULL is returned. |

### OH_ConsumerSurface_CreateWithSingleBufferMode()

```c
OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)
```

**Description**

Create an [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance without using the texture ID as the surface consumer and select whether to set the single-buffer mode. This API is used only for memory rotation at the surface consumer end. The created [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) does not actively perform memory rendering processing. This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This interface must be used together with the [OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy) interface. Otherwise, memory leakage occurs. In single-buffer mode, the [OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage) interface needs to be called to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface.

<!--Device-OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)--><!--Device-OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| bool singleBufferMode | [in] Whether to set the single-buffer mode. The value true indicates that the single-buffer mode is used, and the value false indicates that the single-buffer mode is not used. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | A pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance is returned on success, otherwise NULL is returned. |

### OH_NativeImage_ReleaseTextImage()

```c
int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)
```

**Description**

Unbinds the SurfaceBuffer from the texture and restores the texture to the unused state. In single-buffer mode, you need to call this API to release the texture. Otherwise, the producer cannot apply for a buffer next time. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null or the consumer of the image is null, [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL environment is abnormal, [NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer is not in the buffer, [NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer status does not meet the expectation, [NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the underlying BufferQueue is empty, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_GetColorSpace()

```c
int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)
```

**Description**

Gets the relevant color space of the texture image that recently called [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage). This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)--><!--Device-int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance. |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace)\* colorSpace | [out] is the color space set for [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md). The value is obtained from [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is a null pointer, the image consumer is a null pointer, or the colorSpace is a null pointer, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeImage_AcquireLatestNativeWindowBuffer()

```c
int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)
```

**Description**

Obtain the latest OHNativeWindowBuffer produced by a producer through OH_NativeImage on the consumer end and discard the remaining buffers. The consumer can receive the callback of all available buffers(including discarded buffers) through the callback registered by [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md). This interface cannot be used together with the [OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage) interface. This API creates an OHNativeWindowBuffer. When the OHNativeWindowBuffer is used, you need to increase the value of reference counting by one by calling [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference). When the OHNativeWindowBuffer is used up, you need to decrease the reference count by one through the [OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference) interface. This interface must be used together with the [OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer) interface. Otherwise, memory leakage occurs. When fenceFd is used up, you need to close it. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)--><!--Device-int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the OH_NativeImage instance. |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\*\* nativeWindowBuffer | [out] Level-2 pointer to OHNativeWindowBuffer. |
| int\* fenceFd | [out] Pointer to the file descriptor handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is a null pointer, the image consumer is a null pointer, the nativeWindowBuffer is a null pointer, or the fenceFd is a null pointer, Returns [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When no buffer is available, [NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the buffer fails to be obtained, [NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_IsReleased()

```c
int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)
```

**Description**

Queries whether the texture associated with [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) has been released. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)--><!--Device-int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance. |
| bool\* isReleased | [out] Whether the texture has been released. The value true indicates that the texture is released. The value false indicates that the texture is not released. This parameter is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is a null pointer, the image consumer is a null pointer, or isReleased is a null pointer, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> </ul> |

### OH_NativeImage_Release()

```c
int32_t OH_NativeImage_Release(OH_NativeImage* image)
```

**Description**

Clears the OHNativeWindowBuffer cache for all [OHNativeWindow](capi-oh-nativebuffer-nativewindow.md) and detaches [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) from the OpenGL ES context. This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_Release(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_Release(OH_NativeImage* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>When the interface is successfully executed, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the image is null, the consumer of the image is null, or the producer of the image is null, Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). </li> <li>When the EGL environment is abnormal, [NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> <li>When the EGL interface fails to be invoked, [NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned. </li> </ul> |

### OH_NativeImage_GetScreenInfo()

```c
int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)
```

**Description**

This interface is used to obtain the screen information of the latest frame consumed by [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md). This interface is a non-thread-safe interface.

<!--Device-int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)--><!--Device-int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeImage

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] Pointer to the [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) instance. |
| [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) \*currentFrameRect | [out] Pointer to the [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) structure, which is used to return the offset and size of the valid region of the current frame in the buffer. |
| [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) \*originalRect | [out] Pointer to the [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) structure, which is used to return the offset and size of the original picture in the buffer in the screen coordinate system. |
| float \*angle | [out] It is used to return the rotation angle of the current frame relative to the original picture. The unit is degree(°). The default value is -1.0, indicating that the rotation angle is not set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | When the screen information is obtained successfully, [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) is returned.<br> When image, currentFrameRect, originalRect, or angle is NULL, <br> Return [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode). |


