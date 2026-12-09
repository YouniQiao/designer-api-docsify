# AutoDeviceSwitch（系统接口）

```TypeScript
interface AutoDeviceSwitch extends AutoDeviceSwitchQuery
```

自动切换镜头类，用于使能或去使能自动切换镜头。自动切换镜头能力仅支持折叠屏设备使用，详细开发指导请参考[自动切换摄像头实践](../../../media/camera/camera-auto-switch.md)。

使用建议：自动切换镜头功能由系统自动完成输入设备切换、会话配置和参数接续。如系统发现镜头切换时，两颗镜头的变焦范围不一致，则会通过[AutoDeviceSwitchStatus](arkts-camera-camera-autodeviceswitchstatus-i.md)中的isDeviceCapabilityChanged字段告知应用，但仍需要应用自己处理UX的变更（如变焦范围的调整，需要重新通过[getZoomRatioRange](arkts-camera-camera-zoomquery-i.md#getzoomratiorange)接口获取数据并更新UX），因此更适用于极简UX交互的场景。

**继承/实现关系：** AutoDeviceSwitch extends [AutoDeviceSwitchQuery](arkts-camera-camera-autodeviceswitchquery-i.md)

**起始版本：** 13

<!--Device-camera-interface AutoDeviceSwitch extends AutoDeviceSwitchQuery--><!--Device-camera-interface AutoDeviceSwitch extends AutoDeviceSwitchQuery-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

## 导入模块

```TypeScript
import { camera } from '@kit.CameraKit';
```

## getSwitchableCameras

```TypeScript
getSwitchableCameras(): Array<CameraDevice>
```

获取可切换的镜头列表，包括手机镜头并支持分布式镜头。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AutoDeviceSwitch-getSwitchableCameras(): Array<CameraDevice>--><!--Device-AutoDeviceSwitch-getSwitchableCameras(): Array<CameraDevice>-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**系统接口：** 此接口为系统接口。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array&lt;[CameraDevice](arkts-camera-camera-cameradevice-i.md)&gt; | 可切换的镜头列表。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [7400104](../errorcode-camera.md#7400104-会话未运行) | Operation not supported. |

## switchCamera

```TypeScript
switchCamera(device: CameraDevice): void
```

支持手机镜头和分布式镜头之间的切换。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AutoDeviceSwitch-switchCamera(device: CameraDevice): void--><!--Device-AutoDeviceSwitch-switchCamera(device: CameraDevice): void-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| device | [CameraDevice](arkts-camera-camera-cameradevice-i.md) | 是 | 要切换到的目标镜头设备。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [7400104](../errorcode-camera.md#7400104-会话未运行) | Operation not supported. |
| [7400201](../errorcode-camera.md#7400201-相机服务异常) | Camera service fatal error. |
