# native_image.h

## 概述

定义获取和使用NativeImage的相关函数。NativeImage模块提供了Surface和OpenGL ES纹理之间的桥接能力，支持生产端-消费端的buffer流转机制。 开发者可以通过OH_NativeImage将Surface的内容绑定到OpenGL ES纹理进行渲染，或作为消费端获取buffer进行处理。 使用方法可参考[NativeImage开发指导 (C/C++)](../../../../graphics/native-image-guidelines.md)。

**库：** libnative_image.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**相关模块：** [OH_NativeImage](capi-arkgraphics2d-oh-nativeimage.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) | OH_OnFrameAvailableListener | 一个OH_NativeImage的监听者，通过[OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener)接口注册该监听结构体， 当有buffer可获取时，将触发回调给用户。 |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md) | - | 提供OH_NativeImage结构体声明。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_OnFrameAvailable)(void \*context)](#oh_onframeavailable) | OH_OnFrameAvailable | 有buffer可获取时触发的回调函数。 |
| [OH_NativeImage\* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)](#oh_nativeimage_create) | - | 创建一个OH_NativeImage实例，该实例与OpenGL ES的纹理ID和纹理目标相关联。 本接口需要与[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [OHNativeWindow\* OH_NativeImage_AcquireNativeWindow(OH_NativeImage\* image)](#oh_nativeimage_acquirenativewindow) | - | 获取与OH_NativeImage相关联的OHNativeWindow指针。 本接口为非线程安全类型接口。 本接口获取到的OHNativeWindow无需额外释放，执行[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)会将对应的OHNativeWindow引用计数减一。 当执行[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)时，请将本接口获取到的OHNativeWindow指针置空，防止后续产生野指针。 |
| [int32_t OH_NativeImage_AttachContext(OH_NativeImage\* image, uint32_t textureId)](#oh_nativeimage_attachcontext) | - | 将OH_NativeImage实例附加到当前OpenGL ES上下文，且该OpenGL ES纹理会绑定到GL_TEXTURE_EXTERNAL_OES， 并通过OH_NativeImage进行更新。在需要切换纹理或释放资源时，应调用[OH_NativeImage_DetachContext()](capi-native-image-h.md#oh_nativeimage_detachcontext)解除绑定。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_DetachContext(OH_NativeImage\* image)](#oh_nativeimage_detachcontext) | - | 将OH_NativeImage实例从当前OpenGL ES上下文分离。 本接口与[OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext)配合使用，必须在调用[OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext)之后才能调用本接口。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage\* image)](#oh_nativeimage_updatesurfaceimage) | - | 通过OH_NativeImage获取最新帧更新相关联的OpenGL ES纹理。 本接口需要在OpenGL ES环境上下文的线程中调用。 本接口需要在接收到[OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md)回调后调用。 本接口为非线程安全类型接口。 |
| [int64_t OH_NativeImage_GetTimestamp(OH_NativeImage\* image)](#oh_nativeimage_gettimestamp) | - | 获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的相关时间戳。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_gettransformmatrix) | - | 获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的变换矩阵。 本接口为非线程安全类型接口。(已废弃) |
| [int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage\* image, uint64_t\* surfaceId)](#oh_nativeimage_getsurfaceid) | - | 获取OH_NativeImage的surface编号。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage\* image, OH_OnFrameAvailableListener listener)](#oh_nativeimage_setonframeavailablelistener) | - | 设置帧可用回调。 不允许在回调函数中调用本模块的其他接口。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage\* image)](#oh_nativeimage_unsetonframeavailablelistener) | - | 取消设置帧可用回调。 本接口为非线程安全类型接口。 |
| [void OH_NativeImage_Destroy(OH_NativeImage\*\* image)](#oh_nativeimage_destroy) | - | 销毁通过OH_NativeImage_Create()创建的OH_NativeImage实例，销毁后该OH_NativeImage指针会被赋值为空。 并将对应OHNativeWindow引用计数减一。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_gettransformmatrixv2) | - | 根据生产端设置的旋转角度，获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的变换矩阵。 matrix在[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口调用后，才会更新。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage\* image, float matrix[16])](#oh_nativeimage_getbuffermatrix) | - | Obtains the transform matrix that combines with crop rect.<br> This API returns a transform matrix that combines the crop rect. Note that the matrix will not be updated until <b>OH_NativeImage_UpdateSurfaceImage</b> is called. This interface is a non-thread-safe type interface. |
| [int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\*\* nativeWindowBuffer, int\* fenceFd)](#oh_nativeimage_acquirenativewindowbuffer) | - | 通过消费端的OH_NativeImage获取一个OHNativeWindowBuffer。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口将会创建一个OHNativeWindowBuffer。当使用OHNativeWindowBuffer时，用户需要通过 [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference)接口将其引用计数加一。 当OHNativeWindowBuffer使用完，用户需要通过[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)接口将其引用计数减一。 本接口需要和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)接口配合使用，否则会存在内存泄露。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\* nativeWindowBuffer, int fenceFd)](#oh_nativeimage_releasenativewindowbuffer) | - | 通过OH_NativeImage实例将OHNativeWindowBuffer归还到buffer队列中。 系统会将fenceFd关闭，无需用户close。 当接口返回失败时，需要额外执行一次[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)对buffer引用计数减一， 否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [OH_NativeImage\* OH_ConsumerSurface_Create(void)](#oh_consumersurface_create) | - | 创建一个OH_NativeImage实例，作为surface的消费端。 本接口仅用于surface消费端的内存轮转，创建的OH_NativeImage内部不会主动进行内存渲染处理。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口与[OH_NativeImage_AcquireNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_acquirenativewindowbuffer)和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)配合使用。 本接口需要和[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage\* image, uint64_t usage)](#oh_consumersurface_setdefaultusage) | - | 设置默认读写方式。 本接口为非线程安全类型接口。 |
| [int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage\* image, int32_t width, int32_t height)](#oh_consumersurface_setdefaultsize) | - | 设置几何图形默认尺寸。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage\* image, bool isOpen)](#oh_nativeimage_setdropbuffermode) | - | 设置OH_NativeImage是否为渲染丢帧模式。 处于此模式时，大部分生产端生产的buffer将会被丢弃，最新的buffer会及时上屏渲染。 此模式不能同时保证帧率高的要求。 此接口建议在[OH_NativeImage_Create()](capi-native-image-h.md#oh_nativeimage_create)接口调用后立即调用。 此接口在与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口一起使用的场景下才会生效。 本接口为非线程安全类型接口。 通过[OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener)设置的listener回调不会因为设置了丢帧模式而减少。 |
| [OH_NativeImage\* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)](#oh_nativeimage_createwithsinglebuffermode) | - | 使用纹理ID创建一个OH_NativeImage实例，该实例与OpenGL ES的纹理ID和纹理目标相关联，并选择是否设置单buffer模式。 本接口需要与[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 单buffer模式下，需要调用[OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage)接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。 |
| [OH_NativeImage\* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)](#oh_consumersurface_createwithsinglebuffermode) | - | 不使用纹理ID创建一个[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例，作为surface的消费端，并选择是否设置单buffer模式。 本接口仅用于surface消费端的内存轮转，创建的[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)内部不会主动进行内存渲染处理。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口需要和[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 单buffer模式下，需要调用[OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage)接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage\* image)](#oh_nativeimage_releasetextimage) | - | 解除SurfaceBuffer与纹理的绑定，将纹理恢复到未使用状态。 单buffer模式下，需要调用该接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_GetColorSpace(OH_NativeImage\* image, OH_NativeBuffer_ColorSpace\* colorSpace)](#oh_nativeimage_getcolorspace) | - | 获取最近调用[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)的纹理图像的相关色彩空间。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage\* image, OHNativeWindowBuffer\*\* nativeWindowBuffer, int\* fenceFd)](#oh_nativeimage_acquirelatestnativewindowbuffer) | - | 通过消费端的OH_NativeImage获取一个生产者最近生产的OHNativeWindowBuffer，并将其余buffer丢弃。 消费端可以通过[OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md)注册的回调，收到所有可用buffer（包括被丢弃的buffer）的回调。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口将会创建一个OHNativeWindowBuffer。当使用OHNativeWindowBuffer时，用户需要通过 [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference)接口将其引用计数加一。 当OHNativeWindowBuffer使用完，用户需要通过[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)接口将其引用计数减一。 本接口需要和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)接口配合使用，否则会存在内存泄露。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_IsReleased(OH_NativeImage\* image, bool\* isReleased)](#oh_nativeimage_isreleased) | - | 查询与[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)关联的纹理是否已释放。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_Release(OH_NativeImage\* image)](#oh_nativeimage_release) | - | 清除所有[OHNativeWindow](capi-oh-nativebuffer-nativewindow.md)的OHNativeWindowBuffer缓存，并将[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)从OpenGL ES上下文中分离。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage\* image, OH_NativeBuffer_ScreenInfoRect \*currentFrameRect, OH_NativeBuffer_ScreenInfoRect \*originalRect, float \*angle)](#oh_nativeimage_getscreeninfo) | - | 获取对应的[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)最近消费一帧上的屏幕信息。 该接口为非线程安全类型的接口。 |

## 函数说明

### OH_OnFrameAvailable()

```c
typedef void (*OH_OnFrameAvailable)(void *context)
```

**描述：**

有buffer可获取时触发的回调函数。

<!--Device-typedef void (*OH_OnFrameAvailable)(void *context)--><!--Device-typedef void (*OH_OnFrameAvailable)(void *context)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*context | [in] 用户自定义的上下文信息，会在回调触发时返回给用户。 |

### OH_NativeImage_Create()

```c
OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)
```

**描述：**

创建一个OH_NativeImage实例，该实例与OpenGL ES的纹理ID和纹理目标相关联。 本接口需要与[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)--><!--Device-OH_NativeImage* OH_NativeImage_Create(uint32_t textureId, uint32_t textureTarget)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t textureId | [in] OpenGL ES的纹理ID，OH_NativeImage实例会与之相关联。 |
| uint32_t textureTarget | [in] OpenGL ES的纹理目标，取值范围为GL_TEXTURE_2D和GL_TEXTURE_EXTERNAL_OES，具体可见 [选择纹理类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-arkgraphics-2d-12)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | 创建成功则返回一个指向OH_NativeImage实例的指针，否则返回NULL。 |

### OH_NativeImage_AcquireNativeWindow()

```c
OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)
```

**描述：**

获取与OH_NativeImage相关联的OHNativeWindow指针。 本接口为非线程安全类型接口。 本接口获取到的OHNativeWindow无需额外释放，执行[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)会将对应的OHNativeWindow引用计数减一。 当执行[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)时，请将本接口获取到的OHNativeWindow指针置空，防止后续产生野指针。

<!--Device-OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)--><!--Device-OHNativeWindow* OH_NativeImage_AcquireNativeWindow(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OHNativeWindow\*](capi-oh-nativebuffer-nativewindow.md) | 成功则返回一个指向OHNativeWindow实例的指针，否则返回NULL。 |

### OH_NativeImage_AttachContext()

```c
int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)
```

**描述：**

将OH_NativeImage实例附加到当前OpenGL ES上下文，且该OpenGL ES纹理会绑定到GL_TEXTURE_EXTERNAL_OES， 并通过OH_NativeImage进行更新。在需要切换纹理或释放资源时，应调用[OH_NativeImage_DetachContext()](capi-native-image-h.md#oh_nativeimage_detachcontext)解除绑定。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)--><!--Device-int32_t OH_NativeImage_AttachContext(OH_NativeImage* image, uint32_t textureId)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| uint32_t textureId | [in] 是OH_NativeImage要附加到的OpenGL ES纹理的id。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL环境状态异常，返回[NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL接口调用失败，返回[NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_DetachContext()

```c
int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)
```

**描述：**

将OH_NativeImage实例从当前OpenGL ES上下文分离。 本接口与[OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext)配合使用，必须在调用[OH_NativeImage_AttachContext()](capi-native-image-h.md#oh_nativeimage_attachcontext)之后才能调用本接口。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_DetachContext(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL环境状态异常，返回[NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL接口调用失败，返回[NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_UpdateSurfaceImage()

```c
int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)
```

**描述：**

通过OH_NativeImage获取最新帧更新相关联的OpenGL ES纹理。 本接口需要在OpenGL ES环境上下文的线程中调用。 本接口需要在接收到[OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md)回调后调用。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_UpdateSurfaceImage(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL环境状态异常，返回[NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当没有可用的buffer，返回[NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当获取buffer失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL接口调用失败，返回[NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_GetTimestamp()

```c
int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)
```

**描述：**

获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的相关时间戳。 本接口为非线程安全类型接口。

<!--Device-int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)--><!--Device-int64_t OH_NativeImage_GetTimestamp(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 返回纹理图像的相关时间戳。 |

### OH_NativeImage_GetTransformMatrix()

```c
int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])
```

**描述：**

获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的变换矩阵。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetTransformMatrix(OH_NativeImage* image, float matrix[16])-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**废弃版本：** 12

**替代接口：** OH_NativeImage_GetTransformMatrixV2

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| float matrix[16] | [out] 用来存储要获取的4*4的变化矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或matrix为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当变换矩阵拷贝失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_GetSurfaceId()

```c
int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)
```

**描述：**

获取OH_NativeImage的surface编号。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)--><!--Device-int32_t OH_NativeImage_GetSurfaceId(OH_NativeImage* image, uint64_t* surfaceId)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| uint64_t\* surfaceId | [out] 是指向surface编号的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或surfaceId为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当创建surface失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_SetOnFrameAvailableListener()

```c
int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)
```

**描述：**

设置帧可用回调。 不允许在回调函数中调用本模块的其他接口。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)--><!--Device-int32_t OH_NativeImage_SetOnFrameAvailableListener(OH_NativeImage* image, OH_OnFrameAvailableListener listener)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| [OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md) listener | [in] 表示回调监听者。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或listener为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_UnsetOnFrameAvailableListener()

```c
int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)
```

**描述：**

取消设置帧可用回调。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_UnsetOnFrameAvailableListener(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_Destroy()

```c
void OH_NativeImage_Destroy(OH_NativeImage** image)
```

**描述：**

销毁通过OH_NativeImage_Create()创建的OH_NativeImage实例，销毁后该OH_NativeImage指针会被赋值为空。 并将对应OHNativeWindow引用计数减一。 本接口为非线程安全类型接口。

<!--Device-void OH_NativeImage_Destroy(OH_NativeImage** image)--><!--Device-void OH_NativeImage_Destroy(OH_NativeImage** image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\*\* image | [in] 指向OH_NativeImage实例指针的指针。 |

### OH_NativeImage_GetTransformMatrixV2()

```c
int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])
```

**描述：**

根据生产端设置的旋转角度，获取最近调用OH_NativeImage_UpdateSurfaceImage()的纹理图像的变换矩阵。 matrix在[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口调用后，才会更新。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetTransformMatrixV2(OH_NativeImage* image, float matrix[16])-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| float matrix[16] | [out] 用来存储要获取的4*4的变换矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或matrix为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当变换矩阵拷贝失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_GetBufferMatrix()

```c
int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])
```

**描述：**

Obtains the transform matrix that combines with crop rect.<br> This API returns a transform matrix that combines the crop rect. Note that the matrix will not be updated until <b>OH_NativeImage_UpdateSurfaceImage</b> is called. This interface is a non-thread-safe type interface.

<!--Device-int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])--><!--Device-int32_t OH_NativeImage_GetBufferMatrix(OH_NativeImage* image, float matrix[16])-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | Indicates the pointer to a <b>OH_NativeImage</b> instance. |
| float matrix[16] | Indicates the retrieved 4*4 transform matrix . |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode) 0 - Success. [NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode) 40001000 - image is NULL. [NATIVE_ERROR_MEM_OPERATION_ERROR](capi-graphic-error-code-h.md#ohnativeerrorcode) 30001000 - Memory operation error, failed to get transform matrix. |

### OH_NativeImage_AcquireNativeWindowBuffer()

```c
int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)
```

**描述：**

通过消费端的OH_NativeImage获取一个OHNativeWindowBuffer。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口将会创建一个OHNativeWindowBuffer。当使用OHNativeWindowBuffer时，用户需要通过 [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference)接口将其引用计数加一。 当OHNativeWindowBuffer使用完，用户需要通过[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)接口将其引用计数减一。 本接口需要和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)接口配合使用，否则会存在内存泄露。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)--><!--Device-int32_t OH_NativeImage_AcquireNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\*\* nativeWindowBuffer | [out] 指向OHNativeWindowBuffer指针的指针。 |
| int\* fenceFd | [out] 指向文件描述符句柄的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针、nativeWindowBuffer为空指针或fenceFd为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当没有可用的buffer，返回[NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当获取buffer失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_ReleaseNativeWindowBuffer()

```c
int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)
```

**描述：**

通过OH_NativeImage实例将OHNativeWindowBuffer归还到buffer队列中。 系统会将fenceFd关闭，无需用户close。 当接口返回失败时，需要额外执行一次[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)对buffer引用计数减一， 否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)--><!--Device-int32_t OH_NativeImage_ReleaseNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer* nativeWindowBuffer, int fenceFd)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\* nativeWindowBuffer | [in] 指向OHNativeWindowBuffer实例的指针。 |
| int fenceFd | [in] 文件描述符句柄，用于并发同步控制。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或nativeWindowBuffer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当buffer不在缓存中，返回[NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当buffer状态不符合预期，返回[NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当底层BufferQueue为空，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_ConsumerSurface_Create()

```c
OH_NativeImage* OH_ConsumerSurface_Create(void)
```

**描述：**

创建一个OH_NativeImage实例，作为surface的消费端。 本接口仅用于surface消费端的内存轮转，创建的OH_NativeImage内部不会主动进行内存渲染处理。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口与[OH_NativeImage_AcquireNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_acquirenativewindowbuffer)和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)配合使用。 本接口需要和[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-OH_NativeImage* OH_ConsumerSurface_Create(void)--><!--Device-OH_NativeImage* OH_ConsumerSurface_Create(void)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | 成功则返回一个指向OH_NativeImage实例的指针，否则返回NULL。 |

### OH_ConsumerSurface_SetDefaultUsage()

```c
int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)
```

**描述：**

设置默认读写方式。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)--><!--Device-int32_t OH_ConsumerSurface_SetDefaultUsage(OH_NativeImage* image, uint64_t usage)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| uint64_t usage | [in] 表示读写方式。枚举值参考[OH_NativeBuffer_Usage](capi-native-buffer-h.md#oh_nativebuffer_usage)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_ConsumerSurface_SetDefaultSize()

```c
int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)
```

**描述：**

设置几何图形默认尺寸。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)--><!--Device-int32_t OH_ConsumerSurface_SetDefaultSize(OH_NativeImage* image, int32_t width, int32_t height)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| int32_t width | [in] 表示几何图形宽度，取值范围大于0，单位为像素。 |
| int32_t height | [in] 表示几何图形高度，取值范围大于0，单位为像素。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针、width小于等于0或height小于等于0，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_SetDropBufferMode()

```c
int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)
```

**描述：**

设置OH_NativeImage是否为渲染丢帧模式。 处于此模式时，大部分生产端生产的buffer将会被丢弃，最新的buffer会及时上屏渲染。 此模式不能同时保证帧率高的要求。 此接口建议在[OH_NativeImage_Create()](capi-native-image-h.md#oh_nativeimage_create)接口调用后立即调用。 此接口在与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口一起使用的场景下才会生效。 本接口为非线程安全类型接口。 通过[OH_NativeImage_SetOnFrameAvailableListener()](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener)设置的listener回调不会因为设置了丢帧模式而减少。

<!--Device-int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)--><!--Device-int32_t OH_NativeImage_SetDropBufferMode(OH_NativeImage* image, bool isOpen)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| bool isOpen | [in] 是否设置渲染丢帧。true表示设置为渲染丢帧模式，false表示不设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_CreateWithSingleBufferMode()

```c
OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)
```

**描述：**

使用纹理ID创建一个OH_NativeImage实例，该实例与OpenGL ES的纹理ID和纹理目标相关联，并选择是否设置单buffer模式。 本接口需要与[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 单buffer模式下，需要调用[OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage)接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。

<!--Device-OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)--><!--Device-OH_NativeImage* OH_NativeImage_CreateWithSingleBufferMode(uint32_t textureId, uint32_t textureTarget, bool singleBufferMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t textureId | [in] OpenGL ES的纹理ID，OH_NativeImage实例会与之相关联。 |
| uint32_t textureTarget | [in] OpenGL ES的纹理目标，具体可见选择纹理类型。 |
| bool singleBufferMode | [in] 是否设置单buffer模式。true表示设置为单buffer模式，false表示不设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | 创建成功则返回一个指向OH_NativeImage实例的指针，否则返回NULL。 |

### OH_ConsumerSurface_CreateWithSingleBufferMode()

```c
OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)
```

**描述：**

不使用纹理ID创建一个[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例，作为surface的消费端，并选择是否设置单buffer模式。 本接口仅用于surface消费端的内存轮转，创建的[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)内部不会主动进行内存渲染处理。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口需要和[OH_NativeImage_Destroy()](capi-native-image-h.md#oh_nativeimage_destroy)接口配合使用，否则会存在内存泄露。 单buffer模式下，需要调用[OH_NativeImage_ReleaseTextImage()](capi-native-image-h.md#oh_nativeimage_releasetextimage)接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。

<!--Device-OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)--><!--Device-OH_NativeImage* OH_ConsumerSurface_CreateWithSingleBufferMode(bool singleBufferMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool singleBufferMode | [in] 是否设置单buffer模式。true表示设置为单buffer模式，false表示不设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeImage\*](capi-oh-nativeimage-oh-nativeimage.md) | 成功则返回一个指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针，否则返回NULL。 |

### OH_NativeImage_ReleaseTextImage()

```c
int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)
```

**描述：**

解除SurfaceBuffer与纹理的绑定，将纹理恢复到未使用状态。 单buffer模式下，需要调用该接口释放纹理，否则生产者下次无法申请buffer。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_ReleaseTextImage(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针或image的consumer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL环境状态异常，返回[NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当buffer不在缓存中，返回[NATIVE_ERROR_BUFFER_NOT_IN_CACHE](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当buffer状态不符合预期，返回[NATIVE_ERROR_BUFFER_STATE_INVALID](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当底层BufferQueue为空，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_GetColorSpace()

```c
int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)
```

**描述：**

获取最近调用[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)的纹理图像的相关色彩空间。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)--><!--Device-int32_t OH_NativeImage_GetColorSpace(OH_NativeImage* image, OH_NativeBuffer_ColorSpace* colorSpace)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针。 |
| [OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace)\* colorSpace | [out] 为[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)设置的颜色空间，其值从[OH_NativeBuffer_ColorSpace](capi-buffer-common-h.md#oh_nativebuffer_colorspace)获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或colorSpace为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_AcquireLatestNativeWindowBuffer()

```c
int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)
```

**描述：**

通过消费端的OH_NativeImage获取一个生产者最近生产的OHNativeWindowBuffer，并将其余buffer丢弃。 消费端可以通过[OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md)注册的回调，收到所有可用buffer（包括被丢弃的buffer）的回调。 本接口不能与[OH_NativeImage_UpdateSurfaceImage()](capi-native-image-h.md#oh_nativeimage_updatesurfaceimage)接口同时使用。 本接口将会创建一个OHNativeWindowBuffer。当使用OHNativeWindowBuffer时，用户需要通过 [OH_NativeWindow_NativeObjectReference()](capi-external-window-h.md#oh_nativewindow_nativeobjectreference)接口将其引用计数加一。 当OHNativeWindowBuffer使用完，用户需要通过[OH_NativeWindow_NativeObjectUnreference()](capi-external-window-h.md#oh_nativewindow_nativeobjectunreference)接口将其引用计数减一。 本接口需要和[OH_NativeImage_ReleaseNativeWindowBuffer()](capi-native-image-h.md#oh_nativeimage_releasenativewindowbuffer)接口配合使用，否则会存在内存泄露。 当fenceFd使用完，用户需要将其close。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)--><!--Device-int32_t OH_NativeImage_AcquireLatestNativeWindowBuffer(OH_NativeImage* image, OHNativeWindowBuffer** nativeWindowBuffer, int* fenceFd)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向OH_NativeImage实例的指针。 |
| [OHNativeWindowBuffer](capi-oh-nativebuffer-nativewindowbuffer.md)\*\* nativeWindowBuffer | [out] 指向OHNativeWindowBuffer的二级指针。 |
| int\* fenceFd | [out] 指向文件描述符句柄的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针、nativeWindowBuffer为空指针或fenceFd为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当没有可用的buffer，返回[NATIVE_ERROR_NO_BUFFER](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当获取buffer失败，返回[NATIVE_ERROR_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_IsReleased()

```c
int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)
```

**描述：**

查询与[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)关联的纹理是否已释放。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)--><!--Device-int32_t OH_NativeImage_IsReleased(OH_NativeImage* image, bool* isReleased)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针。 |
| bool\* isReleased | [out] 纹理是否已释放。true表示纹理已释放，false表示纹理未释放，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或isReleased为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_Release()

```c
int32_t OH_NativeImage_Release(OH_NativeImage* image)
```

**描述：**

清除所有[OHNativeWindow](capi-oh-nativebuffer-nativewindow.md)的OHNativeWindowBuffer缓存，并将[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)从OpenGL ES上下文中分离。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeImage_Release(OH_NativeImage* image)--><!--Device-int32_t OH_NativeImage_Release(OH_NativeImage* image)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul> <li>当接口执行成功，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当image为空指针、image的consumer为空指针或image的producer为空指针，返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL环境状态异常，返回[NATIVE_ERROR_EGL_STATE_UNKNOWN](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> <li>当EGL接口调用失败，返回[NATIVE_ERROR_EGL_API_FAILED](capi-graphic-error-code-h.md#ohnativeerrorcode)。</li> </ul> |

### OH_NativeImage_GetScreenInfo()

```c
int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)
```

**描述：**

获取对应的[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)最近消费一帧上的屏幕信息。 该接口为非线程安全类型的接口。

<!--Device-int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)--><!--Device-int32_t OH_NativeImage_GetScreenInfo(OH_NativeImage* image, OH_NativeBuffer_ScreenInfoRect *currentFrameRect, OH_NativeBuffer_ScreenInfoRect *originalRect, float *angle)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)\* image | [in] 指向[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)实例的指针。 |
| [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) \*currentFrameRect | [out] 指向[OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md)结构体的指针， 用于返回当前帧有效区域在缓冲区中的偏移和大小。 |
| [OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md) \*originalRect | [out] 指向[OH_NativeBuffer_ScreenInfoRect](capi-oh-nativebuffer-oh-nativebuffer-screeninforect.md)结构体的指针， 用于返回该缓冲区原始画面在屏幕坐标系中的偏移和大小。 |
| float \*angle | [out] 用于返回当前帧画面相对于原始画面的旋转角度，单位为度（°），默认值为-1.0，表示未进行设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 当获取屏幕信息成功时，返回[NATIVE_ERROR_OK](capi-graphic-error-code-h.md#ohnativeerrorcode)。<br>当image、currentFrameRect、originalRect或angle为NULL时，<br>返回[NATIVE_ERROR_INVALID_ARGUMENTS](capi-graphic-error-code-h.md#ohnativeerrorcode)。 |


