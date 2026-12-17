# SceneFeatureDetectionResult

```TypeScript
interface SceneFeatureDetectionResult
```

场景检测结果信息。

**起始版本：** 26.1.0

<!--Device-camera-interface SceneFeatureDetectionResult--><!--Device-camera-interface SceneFeatureDetectionResult-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

## 导入模块

```TypeScript
import { camera } from '@kit.CameraKit';
```

## detected

```TypeScript
readonly detected: boolean
```

表示是否检测到指定特性场景。true为检测到指定特性场景，false为未检测到指定特性场景。

**类型：** boolean

**起始版本：** 26.1.0

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SceneFeatureDetectionResult-readonly detected: boolean--><!--Device-SceneFeatureDetectionResult-readonly detected: boolean-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

## featureType

```TypeScript
readonly featureType: SceneFeatureType
```

特性类型。

**类型：** [SceneFeatureType](arkts-camera-camera-scenefeaturetype-e.md)

**起始版本：** 26.1.0

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SceneFeatureDetectionResult-readonly featureType: SceneFeatureType--><!--Device-SceneFeatureDetectionResult-readonly featureType: SceneFeatureType-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core
