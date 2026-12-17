# SceneDetection

```TypeScript
interface SceneDetection extends SceneDetectionQuery
```

相机场景检测是指在识别到对应场景后，可以通过监听接口获取对应的场景信息，由应用按需启用针对该场景的功能增强，比如，在检测到暗光增强场景后，系统将该场景信息返回给应用，应用启用该增强特性后，相机会拉长曝光时长，以提升暗光的拍摄效果。继承[SceneDetectionQuery](arkts-camera-camera-scenedetectionquery-i.md)。

**继承/实现关系：** SceneDetection extends [SceneDetectionQuery](arkts-camera-camera-scenedetectionquery-i.md)

**起始版本：** 26.1.0

<!--Device-camera-interface SceneDetection extends SceneDetectionQuery--><!--Device-camera-interface SceneDetection extends SceneDetectionQuery-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

## 导入模块

```TypeScript
import { camera } from '@kit.CameraKit';
```

## setSceneFeatureEnabled

```TypeScript
setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void
```

启用或关闭场景特性，该接口应当在收到对应场景检测回调结果[SceneFeatureDetectionResult] [SceneFeatureDetectionResult](arkts-camera-camera-scenefeaturedetectionresult-i.md)之后调用。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-SceneDetection-setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void--><!--Device-SceneDetection-setSceneFeatureEnabled(type: SceneFeatureType, enable: boolean): void-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [SceneFeatureType](arkts-camera-camera-scenefeaturetype-e.md) | 是 | 指定需要开启或关闭的特性。 |
| enable | boolean | 是 | true表明开启指定特性，false表明关闭指定特性。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [7400103](../errorcode-camera.md#7400103-会话未配置) | Session not config. |
| [7400115](../errorcode-camera.md#7400115-参数超出范围) | Parameter out of the range. The type value is invalid. Check the SceneFeatureType enum for valid values. |
