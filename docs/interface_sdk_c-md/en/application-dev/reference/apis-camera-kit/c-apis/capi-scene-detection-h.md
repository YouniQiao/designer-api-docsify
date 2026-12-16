# scene_detection.h

## Overview

This document describes the APIs related to scene detection. After a scene is detected, the scene information can be obtained through the listening API. The application can then enable the enhancement function for the detected scene as required. For example, after detecting a low-light enhancement scene, the system returns the scene information to the application. After the application enables the enhancement function, the camera will prolong the exposure timeto improve the shooting effect in low light.

**File to Include**: <ohcamera/scene_detection.h>

**Library**: libohcamera.so

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Related module**: [Camera](capi-camera-kit-camera.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) | OH_Camera_SceneFeatureDetectionResult | Indicates the detection result of the scenario feature. After registering the LI scenario detection interface, you can call back [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) to obtain the pointer of the detection result. |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) | OH_Camera_SceneDetection | Defines the scenario detection structure. You can call OH_CaptureSession_GetSceneDetection to obtain the pointer of the scene detection object. The life cycle of the pointer is controlled by CaptureSession and does not need to be released. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Camera_SceneFeatureType](#oh_camera_scenefeaturetype) | OH_Camera_SceneFeatureType | Enumeration definition of the camera scene feature type. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_Camera_SceneDetection_OnFeatureDetection)(void \*context, OH_Camera_SceneFeatureDetectionResult \*detectionResult)](#oh_camera_scenedetection_onfeaturedetection) | OH_Camera_SceneDetection_OnFeatureDetection | Defines the callback function of the scene detection feature (such as dark light enhancement). |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult \*detectionResult, OH_Camera_SceneFeatureType \*type)](#oh_camera_scenefeaturedetectionresult_getfeaturetype) | - | Obtains the feature type of the detection result. |
| [Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult \*detectionResult, bool \*isDetected)](#oh_camera_scenefeaturedetectionresult_isscenedetected) | - | Queries whether a feature scene is detected by the camera. |
| [bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection \*sceneDetection, OH_Camera_SceneFeatureType type)](#oh_camera_scenedetection_isscenefeaturesupported) | - | Queries whether a specified scenario supports detection. |
| [Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection \*sceneDetection, OH_Camera_SceneFeatureType type, bool enable)](#oh_camera_scenedetection_setscenefeatureenabled) | - | Enables or disables the specified scene properties. |
| [Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection \*sceneDetection, void \*context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback) | - | Registers the callback function of the scenario feature detection result. After this callback is registered, it is called when the scene detection changes. |
| [Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection \*sceneDetection, void \*context, OH_Camera_SceneDetection_OnFeatureDetection callback)](#oh_camera_scenedetection_unregisterscenefeaturedetectioncallback) | - | Callback function for unregistering scenario feature detection results. |

## Enum type description

### OH_Camera_SceneFeatureType

```c
enum OH_Camera_SceneFeatureType
```

**Description**

Enumeration definition of the camera scene feature type.

<!--Device-enum OH_Camera_SceneFeatureType--><!--Device-enum OH_Camera_SceneFeatureType-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_CAMERA_LOW_LIGHT_BOOST = 0 | Dark light enhancement: dynamically adjusts the exposure duration based on the ambient brightness.<br>**Since**: 26.1.0<br><!--Device-OH_CAMERA_LOW_LIGHT_BOOST = 0--><!--Device-OH_CAMERA_LOW_LIGHT_BOOST = 0-End--> |


## Function description

### OH_Camera_SceneDetection_OnFeatureDetection()

```c
typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)
```

**Description**

Defines the callback function of the scene detection feature (such as dark light enhancement).

<!--Device-typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)--><!--Device-typedef void (*OH_Camera_SceneDetection_OnFeatureDetection)(void *context, OH_Camera_SceneFeatureDetectionResult *detectionResult)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*context | [in] Context transferred by the user through [OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback()](capi-scene-detection-h.md#oh_camera_scenedetection_registerscenefeaturedetectionresultcallback). |
| [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] Pointer to [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) returned by the callback. This parameter is valid only during the callback. |

### OH_Camera_SceneFeatureDetectionResult_GetFeatureType()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)
```

**Description**

Obtains the feature type of the detection result.

<!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)--><!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_GetFeatureType(const OH_Camera_SceneFeatureDetectionResult *detectionResult, OH_Camera_SceneFeatureType *type)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] Pointer to the [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) instance. |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) \*type | [out] Pointer to [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype), which is used to receive the scenario feature type. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): Operation succeeded. </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): The parameter is missing or the parameter type is incorrect. </li> </ul> |

### OH_Camera_SceneFeatureDetectionResult_IsSceneDetected()

```c
Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)
```

**Description**

Queries whether a feature scene is detected by the camera.

<!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)--><!--Device-Camera_ErrorCode OH_Camera_SceneFeatureDetectionResult_IsSceneDetected(const OH_Camera_SceneFeatureDetectionResult *detectionResult, bool *isDetected)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) \*detectionResult | [in] Pointer to the [OH_Camera_SceneFeatureDetectionResult](capi-camera-oh-camera-scenefeaturedetectionresult.md) instance. |
| bool \*isDetected | [out] Pointer to the result. If true is returned, the scenario is detected. If false is returned, the scenario is not detected. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): Operation succeeded. </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): The parameter is missing or the parameter type is incorrect. </li> </ul> |

### OH_Camera_SceneDetection_IsSceneFeatureSupported()

```c
bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)
```

**Description**

Queries whether a specified scenario supports detection.

<!--Device-bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)--><!--Device-bool OH_Camera_SceneDetection_IsSceneFeatureSupported(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] Pointer to the [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) instance. |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) type | [in] Type of the scenario feature to be queried [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | If true is returned, this scenario is supported. If false is returned, this scenario is not supported. |

### OH_Camera_SceneDetection_SetSceneFeatureEnabled()

```c
Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)
```

**Description**

Enables or disables the specified scene properties.

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_SetSceneFeatureEnabled(const OH_Camera_SceneDetection *sceneDetection, OH_Camera_SceneFeatureType type, bool enable)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] Pointer to the scene detection[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) instance. |
| [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype) type | [in] Target scenario feature type [OH_Camera_SceneFeatureType](capi-scene-detection-h.md#oh_camera_scenefeaturetype). |
| bool enable | [in] true indicates that the scenario feature is enabled, and false indicates that the scenario feature is disabled. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): Operation succeeded. </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): The parameter is missing or the parameter type is incorrect. </li> <li>[CAMERA_ERROR_CAPABILITY_NOT_SUPPORTED](capi-camera-h.md#camera_errorcode): The feature is not supported. </li> <li>[CAMERA_SESSION_NOT_CONFIG](capi-camera-h.md#camera_errorcode): The session is not configured. </li> <li>[CAMERA_ERROR_PARAM_OUT_OF_RANGE](capi-camera-h.md#camera_errorcode): The enumerated parameter is out of the type range. </li> </ul> |

### OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**Description**

Registers the callback function of the scenario feature detection result. After this callback is registered, it is called when the scene detection changes.

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_RegisterSceneFeatureDetectionResultCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] Pointer to the scene detection[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) instance. |
| void \*context | [in] Pointer to the user-defined context. |
| [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) callback | [in] Registered callback function [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection). |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): Operation succeeded. </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): The parameter is missing or the parameter type is incorrect. </li> </ul> |

### OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback()

```c
Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)
```

**Description**

Callback function for unregistering scenario feature detection results.

<!--Device-Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)--><!--Device-Camera_ErrorCode OH_Camera_SceneDetection_UnregisterSceneFeatureDetectionCallback(OH_Camera_SceneDetection *sceneDetection, void *context, OH_Camera_SceneDetection_OnFeatureDetection callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) \*sceneDetection | [in] Pointer to the scene detection[OH_Camera_SceneDetection](capi-camera-oh-camera-scenedetection.md) instance. |
| void \*context | [in] Pointer to the user-defined context. |
| [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) callback | [in] Callback function [OH_Camera_SceneDetection_OnFeatureDetection](capi-scene-detection-h.md#oh_camera_scenedetection_onfeaturedetection) for deregistration. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>[CAMERA_OK](capi-camera-h.md#camera_errorcode): Operation succeeded. </li> <li>[CAMERA_INVALID_ARGUMENT](capi-camera-h.md#camera_errorcode): The parameter is missing or the parameter type is incorrect. </li> </ul> |


