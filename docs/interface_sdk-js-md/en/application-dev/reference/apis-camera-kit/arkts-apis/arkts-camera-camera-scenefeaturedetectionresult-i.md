# SceneFeatureDetectionResult

```TypeScript
interface SceneFeatureDetectionResult
```

Describes the scene feature detection result.

**Since:** 26.1.0

<!--Device-camera-interface SceneFeatureDetectionResult--><!--Device-camera-interface SceneFeatureDetectionResult-End-->

**System capability:** SystemCapability.Multimedia.Camera.Core

## Modules to Import

```TypeScript
import { camera } from '@kit.CameraKit';
```

## detected

```TypeScript
readonly detected: boolean
```

Whether the specified scene feature is detected. **true** if detected, **false** otherwise.

**Type:** boolean

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SceneFeatureDetectionResult-readonly detected: boolean--><!--Device-SceneFeatureDetectionResult-readonly detected: boolean-End-->

**System capability:** SystemCapability.Multimedia.Camera.Core

## featureType

```TypeScript
readonly featureType: SceneFeatureType
```

Scene feature type.

**Type:** [SceneFeatureType](arkts-camera-camera-scenefeaturetype-e.md)

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-SceneFeatureDetectionResult-readonly featureType: SceneFeatureType--><!--Device-SceneFeatureDetectionResult-readonly featureType: SceneFeatureType-End-->

**System capability:** SystemCapability.Multimedia.Camera.Core
