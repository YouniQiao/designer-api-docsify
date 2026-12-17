# scene_detection.h

## 概述

本文档提供场景检测相关的接口定义，相机场景检测是指在识别到对应场景后，可以通过监听接口获取对应的场景信息， 由应用按需启用针对该场景的功能增强，比如，在检测到暗光增强场景后，系统将该场景信息返回给应用，应用启用该增强特性后， 相机会拉长曝光时长，以提升暗光的拍摄效果。

**引用文件：** <ohcamera/scene_detection.h>

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**相关模块：** [Camera](capi-camera-kit-camera.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) | OH_Camera_SceneFeatureDetectionResult | 场景特性检测结果。 注册监听场景检测接口后，可通过[OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection)回调得到检测结果的指针。 |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) | OH_Camera_SceneDetection | 场景检测结构体定义。 可通过调用OH_CaptureSession_GetSceneDetection 获取场景检测对象的指针，该指针的生命周期由CaptureSession管控， 调用者无需释放。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) | OH_Camera_SceneFeatureType | 相机场景特性类型枚举定义。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_Camera_SceneDetection_OnFeatureDetection)(void \*context, OH_Camera_SceneFeatureDetectionResult \*detectionResult)](#oh_camera_scenedetection_onfeaturedetection) | OH_Camera_SceneDetection_OnFeatureDetection | 定义场景检测特性（比如暗光增强）的回调函数。 |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult \*detectionResult, OH_Camera_SceneFeatureType \*type)](#oh_camera_scenefeaturedetectionresult_getfeaturetype) | - | 获取检测结果的特性类型 |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult \*detectionResult, bool \*isDetected)](#oh_camera_scenefeaturedetectionresult_isscenedetected) | - | 查询某个特性场景是否被相机检测到。 |
| [bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection \*sceneDetection, OH_Camera_SceneFeatureType type)](#oh_camera_scenedetection_isscenefeaturesupported) | - | 查询指定的场景是否支持被检测。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection \*sceneDetection, OH_Camera_SceneFeatureType type, bool enable)](#oh_camera_scenedetection_setscenefeatureenabled) | - | 启用或关闭指定场景特性。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection \*sceneDetection, void \*context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback) | - | 注册场景特性检测结果的回调函数。 注册此回调后，当场景检测发生变化时，会调用该回调。 |
| [Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection \*sceneDetection, void \*context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_unregisterscenefeaturedetectioncallback) | - | 取消注册场景特性检测结果的回调函数。 |

## 枚举类型说明

### OH_Camera_SceneFeatureType

```c
enum OH_Camera_SceneFeatureType
```

**描述：**

相机场景特性类型枚举定义。

<!--Device-enum OH_Camera_SceneFeatureType--><!--Device-enum OH_Camera_SceneFeatureType-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CAMERA_LOW_LIGHT_BOOST = 0 | 暗光增强，根据环境的亮度动态调整曝光的时长。<br>**起始版本：** 26.1.0<br><!--Device-OH_CAMERA_LOW_LIGHT_BOOST = 0--><!--Device-OH_CAMERA_LOW_LIGHT_BOOST = 0-End--> |


## 函数说明

### OH_Camera_SceneDetection_OnFeatureDetection()

```c
typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)
```

**描述：**

定义场景检测特性（比如暗光增强）的回调函数。

<!--Device-typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)--><!--Device-typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| void \*context | [in] 用户通过OH_Camera_SceneDetection_RegistersceneFeatureDetectionResultCallback传入的上下文。 |
| [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] 回调返回的指向[OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) 的指针，仅回调期间有效。 |

### OH_Camera_SceneFeatureDetectionResult_GetFeatureType()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)
```

**描述：**

获取检测结果的特性类型

<!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)--><!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] 指向[OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) 实例的指针。 |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) \*type | [out] 指向[OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype)的指针，用于接收场景特性类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): 操作成功。 </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): 缺少参数或参数类型不正确。 </li> </ul> |

### OH_Camera_SceneFeatureDetectionResult_IsSceneDetected()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)
```

**描述：**

查询某个特性场景是否被相机检测到。

<!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)--><!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] 指向[OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) 实例的指针。 |
| bool \*isDetected | [out] 指向结果的指针，返回true表示场景被检测到，返回false表示场景未被检测到。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): 操作成功。</li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): 缺少参数或参数类型不正确。</li> </ul> |

### OH_Camera_SceneDetection_IsSceneFeatureSupported()

```c
bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)
```

**描述：**

查询指定的场景是否支持被检测。

<!--Device-bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)--><!--Device-bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] 指向[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) 实例的指针。 |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) type | [in] 要查询的场景特性类型 [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 如果返回true表示支持此场景特性，如果返回false表示不支持。 |

### OH_Camera_SceneDetection_SetSceneFeatureEnabled()

```c
Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)
```

**描述：**

启用或关闭指定场景特性。

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] 指向[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) 实例的指针。 |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) type | [in] 目标场景特性类型 [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype)。 |
| bool enable | [in] true表示启用场景特性，false表示关闭场景特性。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): 操作成功。</li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): 缺少参数或参数类型不正确。</li> <li>[CAMERA_ERROR_CAPABILITY_NOT_SUPPORTED](capi-camera-h.md#camera_errorcode): 特性不受支持。</li> <li>[CAMERA_SESSION_NOT_CONFIG](capi-camera-h.md#camera_errorcode): 会话未完成配置。</li> <li>[CAMERA_ERROR_PARAM_OUT_OF_RANGE](capi-camera-h.md#camera_errorcode): 枚举参数超出类型范围。</li> </ul> |

### OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**描述：**

注册场景特性检测结果的回调函数。 注册此回调后，当场景检测发生变化时，会调用该回调。

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] 指向场景检测[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) 实例的指针。 |
| void \*context | [in] 指向自定义上下文的指针。 |
| [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) callback | [in] 注册的回调函数[OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): 操作成功。</li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): 缺少参数或参数类型不正确。</li> </ul> |

### OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**描述：**

取消注册场景特性检测结果的回调函数。

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] 指向场景检测 [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) 实例的指针。 |
| void \*context | [in] 指向自定义上下文的指针。 |
| [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) callback | [in] 注销的回调函数[OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): 操作成功。</li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): 缺少参数或参数类型不正确。</li> </ul> |


