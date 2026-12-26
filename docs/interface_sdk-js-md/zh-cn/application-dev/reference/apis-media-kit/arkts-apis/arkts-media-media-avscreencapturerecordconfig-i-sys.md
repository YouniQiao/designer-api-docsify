# AVScreenCaptureRecordConfig（系统接口）

```TypeScript
interface AVScreenCaptureRecordConfig
```

表示录屏参数配置。

**起始版本：** 12

<!--Device-media-interface AVScreenCaptureRecordConfig--><!--Device-media-interface AVScreenCaptureRecordConfig-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

## 导入模块

```TypeScript
import { media } from '@kit.MediaKit';
```

## frameOrientation

```TypeScript
frameOrientation?: number
```

录屏画面的初始方向角度。有效取值为0、90、180、270，单位为度（°）。<br>设置为其他值时返回参数错误。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AVScreenCaptureRecordConfig-frameOrientation?: int--><!--Device-AVScreenCaptureRecordConfig-frameOrientation?: int-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**系统接口：** 此接口为系统接口。
