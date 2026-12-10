# SceneDetection

```TypeScript
interface SceneDetection extends SceneDetectionQuery
```

Camera scenario detection means that after a corresponding scenario is identified, the corresponding scenario information may be obtained through a listening interface, and the application enables function enhancement for the scenario as required. For example, after detecting a dark light enhancement scenario, the system returns the scenario information to the application. When this enhancement is enabled, the camera lengthens the exposure time to improve low-light shooting. Inherits (SceneDetectionQuery}[SceneDetectionQuery](arkts-camera-camera-scenedetectionquery-i.md).

**Inheritance/Implementation:** SceneDetection extends [SceneDetectionQuery](arkts-camera-camera-scenedetectionquery-i.md)

**Since:** 26.1.0

<!--Device-camera-interface SceneDetection extends SceneDetectionQuery--><!--Device-camera-interface SceneDetection extends SceneDetectionQuery-End-->

**System capability:** SystemCapability.Multimedia.Camera.Core

## Modules to Import

```TypeScript
import { camera } from '@kit.CameraKit';
```

## setSceneFeatureEnabled

```TypeScript
setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void
```

Enables or disables a scene feature. This interface must be invoked after the corresponding scenario detection callback result [SceneFeatureDetectionResult] [SceneFeatureDetectionResult](arkts-camera-camera-scenefeaturedetectionresult-i.md) is received.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SceneDetection-setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void--><!--Device-SceneDetection-setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void-End-->

**System capability:** SystemCapability.Multimedia.Camera.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| type | [SceneFeatureType](arkts-camera-camera-scenefeaturetype-e.md) | Yes | Specifies the feature to be enable or disable. |
| enable | boolean | Yes | The value true indicates that the specified feature is enabled, and the value false indicates that the specified feature is disabled. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [7400103](../errorcode-camera.md#7400103-session-not-configured) | Session not config. |
| [7400115](../errorcode-camera.md#7400115-parameter-out-of-range) | Parameter out of the range. The type value is invalid. Check the SceneFeatureType enum for valid values. |
